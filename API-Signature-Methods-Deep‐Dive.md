## API Signature Methods Deep-Dive

### HMAC-SHA256 Signatures

#### Signature Generation
```csharp
public class HmacSignatureService
{
    public string GenerateSignature(string secretKey, string method, string path, 
        long timestamp, string body = "")
    {
        // Create string to sign
        var stringToSign = $"{method}\n{path}\n{timestamp}\n{body}";
        
        // Generate HMAC signature
        using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secretKey));
        var hashBytes = hmac.ComputeHash(Encoding.UTF8.GetBytes(stringToSign));
        
        return Convert.ToHexString(hashBytes).ToLower();
    }
}

// Usage example
public class ApiClient
{
    private readonly HmacSignatureService _signatureService;
    private readonly HttpClient _httpClient;
    
    public async Task<T> MakeSignedRequestAsync<T>(string secretKey, string method, 
        string path, object requestBody = null)
    {
        var timestamp = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
        var body = requestBody != null ? JsonSerializer.Serialize(requestBody) : "";
        
        var signature = _signatureService.GenerateSignature(
            secretKey, method, path, timestamp, body);

        var request = new HttpRequestMessage(new HttpMethod(method), path);
        request.Headers.Add("X-Timestamp", timestamp.ToString());
        request.Headers.Add("X-Signature", signature);
        
        if (!string.IsNullOrEmpty(body))
        {
            request.Content = new StringContent(body, Encoding.UTF8, "application/json");
        }

        var response = await _httpClient.SendAsync(request);
        var content = await response.Content.ReadAsStringAsync();
        
        return JsonSerializer.Deserialize<T>(content);
    }
}
```

#### Signature Validation
```csharp
// ASP.NET Core middleware for signature validation
public class HmacSignatureMiddleware
{
    private readonly RequestDelegate _next;
    private readonly HmacSignatureService _signatureService;
    private readonly IConfiguration _config;

    public HmacSignatureMiddleware(RequestDelegate next, 
        HmacSignatureService signatureService, IConfiguration config)
    {
        _next = next;
        _signatureService = signatureService;
        _config = config;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        if (!await ValidateSignatureAsync(context))
        {
            context.Response.StatusCode = 401;
            await context.Response.WriteAsync("Invalid signature");
            return;
        }

        await _next(context);
    }

    private async Task<bool> ValidateSignatureAsync(HttpContext context)
    {
        var timestampHeader = context.Request.Headers["X-Timestamp"].FirstOrDefault();
        var providedSignature = context.Request.Headers["X-Signature"].FirstOrDefault();

        if (string.IsNullOrEmpty(timestampHeader) || string.IsNullOrEmpty(providedSignature))
        {
            return false;
        }

        // Check timestamp (prevent replay attacks)
        if (!long.TryParse(timestampHeader, out var timestamp))
        {
            return false;
        }

        var currentTime = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
        var timeDifference = Math.Abs(currentTime - timestamp);
        
        if (timeDifference > 300) // 5 minute window
        {
            return false; // Request timestamp too old
        }

        // Read request body
        context.Request.EnableBuffering();
        using var reader = new StreamReader(context.Request.Body, leaveOpen: true);
        var body = await reader.ReadToEndAsync();
        context.Request.Body.Position = 0;

        // Recreate signature
        var secretKey = _config["Api:SecretKey"];
        var expectedSignature = _signatureService.GenerateSignature(
            secretKey,
            context.Request.Method,
            context.Request.Path,
            timestamp,
            body
        );

        // Compare signatures (prevent timing attacks)
        return CryptographicOperations.FixedTimeEquals(
            Encoding.UTF8.GetBytes(expectedSignature),
            Encoding.UTF8.GetBytes(providedSignature)
        );
    }
}

// Registration in Startup.cs or Program.cs
public void Configure(IApplicationBuilder app)
{
    app.UseMiddleware<HmacSignatureMiddleware>();
    // ... other middleware
}
```