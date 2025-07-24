## Mutual TLS (mTLS) Deep-Dive

### Certificate-Based Authentication

#### Client Certificate Setup
```csharp
public class MutualTlsClient
{
    private readonly HttpClient _httpClient;

    public MutualTlsClient(string clientCertPath, string clientKeyPath, string caCertPath)
    {
        var handler = new HttpClientHandler();
        
        // Load client certificate
        var clientCert = new X509Certificate2(clientCertPath, clientKeyPath);
        handler.ClientCertificates.Add(clientCert);
        
        // Configure certificate validation
        handler.ServerCertificateCustomValidationCallback = (sender, cert, chain, errors) =>
        {
            // Custom validation logic here
            // For production, implement proper certificate validation
            return ValidateServerCertificate(cert, caCertPath);
        };

        _httpClient = new HttpClient(handler);
    }

    private bool ValidateServerCertificate(X509Certificate2 cert, string caCertPath)
    {
        try
        {
            var caCert = new X509Certificate2(caCertPath);
            var chain = new X509Chain();
            chain.ChainPolicy.ExtraStore.Add(caCert);
            chain.ChainPolicy.VerificationFlags = X509VerificationFlags.AllowUnknownCertificateAuthority;
            
            return chain.Build(cert);
        }
        catch
        {
            return false;
        }
    }

    public async Task<T> MakeSecureRequestAsync<T>(string endpoint)
    {
        var response = await _httpClient.GetAsync($"https://api.example.com/{endpoint}");
        var content = await response.Content.ReadAsStringAsync();
        
        return JsonSerializer.Deserialize<T>(content);
    }
}
```

#### Server-Side Certificate Validation
```csharp
// ASP.NET Core configuration for mTLS
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.Configure<KestrelServerOptions>(options =>
        {
            options.ConfigureHttpsDefaults(httpsOptions =>
            {
                httpsOptions.ClientCertificateMode = ClientCertificateMode.RequireCertificate;
                httpsOptions.CheckCertificateRevocation = true;
            });
        });

        services.AddAuthentication("Certificate")
            .AddCertificate(options =>
            {
                options.AllowedCertificateTypes = CertificateTypes.All;
                options.Events = new CertificateAuthenticationEvents
                {
                    OnCertificateValidated = context =>
                    {
                        var validationService = context.HttpContext
                            .RequestServices.GetRequiredService<ICertificateValidationService>();
                        
                        if (validationService.IsAuthorized(context.ClientCertificate))
                        {
                            var claims = new[]
                            {
                                new Claim(ClaimTypes.NameIdentifier, 
                                    context.ClientCertificate.Subject),
                                new Claim(ClaimTypes.Name, 
                                    context.ClientCertificate.GetNameInfo(X509NameType.SimpleName, false))
                            };

                            context.Principal = new ClaimsPrincipal(
                                new ClaimsIdentity(claims, context.Scheme.Name));
                            context.Success();
                        }
                        else
                        {
                            context.Fail("Certificate not authorized");
                        }

                        return Task.CompletedTask;
                    }
                };
            });

        services.AddScoped<ICertificateValidationService, CertificateValidationService>();
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        app.UseAuthentication();
        app.UseAuthorization();
        // ... other middleware
    }
}

[ApiController]
[Authorize(AuthenticationSchemes = "Certificate")]
public class SecureController : ControllerBase
{
    [HttpGet("secure-endpoint")]
    public IActionResult SecureEndpoint()
    {
        // Access client certificate information
        var clientCert = HttpContext.Connection.ClientCertificate;
        var certSubject = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var certName = User.FindFirst(ClaimTypes.Name)?.Value;

        return Ok(new 
        { 
            Message = "Access granted", 
            Client = certName,
            Subject = certSubject,
            Thumbprint = clientCert?.Thumbprint
        });
    }
}

public interface ICertificateValidationService
{
    bool IsAuthorized(X509Certificate2 certificate);
}

public class CertificateValidationService : ICertificateValidationService
{
    private readonly ILogger<CertificateValidationService> _logger;
    private readonly IConfiguration _config;

    public CertificateValidationService(
        ILogger<CertificateValidationService> logger, 
        IConfiguration config)
    {
        _logger = logger;
        _config = config;
    }

    public bool IsAuthorized(X509Certificate2 certificate)
    {
        try
        {
            // Validate certificate chain
            if (!ValidateCertificateChain(certificate))
            {
                _logger.LogWarning("Certificate chain validation failed for {Subject}", 
                    certificate.Subject);
                return false;
            }

            // Check against whitelist
            if (!ValidateCertificateAgainstWhitelist(certificate))
            {
                _logger.LogWarning("Certificate not in whitelist: {Subject}", 
                    certificate.Subject);
                return false;
            }

            // Check expiration
            if (certificate.NotAfter < DateTime.UtcNow)
            {
                _logger.LogWarning("Certificate expired: {Subject}", certificate.Subject);
                return false;
            }

            _logger.LogInformation("Certificate authorized: {Subject}", certificate.Subject);
            return true;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error validating certificate {Subject}", certificate.Subject);
            return false;
        }
    }

    private bool ValidateCertificateChain(X509Certificate2 certificate)
    {
        using var chain = new X509Chain();
        chain.ChainPolicy.VerificationFlags = X509VerificationFlags.IgnoreWrongUsage;
        return chain.Build(certificate);
    }

    private bool ValidateCertificateAgainstWhitelist(X509Certificate2 certificate)
    {
        var allowedThumbprints = _config.GetSection("mTLS:AllowedThumbprints")
            .Get<string[]>() ?? Array.Empty<string>();
        
        var allowedSubjects = _config.GetSection("mTLS:AllowedSubjects")
            .Get<string[]>() ?? Array.Empty<string>();

        return allowedThumbprints.Contains(certificate.Thumbprint, StringComparer.OrdinalIgnoreCase) ||
               allowedSubjects.Contains(certificate.Subject);
    }
}
```Context(ssl.PROTOCOL_TLSv1_2)
context.load_cert_chain('server.crt', 'server.key')
context.load_verify_locations('ca.crt')
context.verify_mode = ssl.CERT_REQUIRED

app.run(host='0.0.0.0', port=443, ssl_context=context)
```

### mTLS vs Other Methods

| Aspect | mTLS | API Keys | OAuth 2.0 |
|--------|------|----------|-----------|
| **Complexity** | High | Low | Medium |
| **Security** | Very High | Medium | High |
| **Certificate Management** | Required | Not Required | Not Required |
| **Revocation** | CRL/OCSP | Database Update | Token Revocation |
| **Use Case** | High Security | General Purpose | User Delegation |
