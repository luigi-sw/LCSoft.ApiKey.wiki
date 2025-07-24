## OAuth 2.0 Deep-Dive

### The Four Flows Explained

#### 1. Authorization Code Flow (Most Secure)
**Use Case:** Web applications with server-side components

```
1. User Authentication (Phase 1):
   User → Login → Authorization Server → Authenticated

2. API Authorization (Phase 2):
   App → Authorization Code → Access Token → API Access
```

**Implementation:**
```javascript
// Step 1: User authenticates and grants permission
const authUrl = `https://auth.example.com/oauth/authorize?
  client_id=${clientId}&
  response_type=code&
  redirect_uri=${redirectUri}&
  scope=read:profile write:data`;

// Step 2: Exchange code for token (server-side)
const tokenResponse = await fetch('https://auth.example.com/oauth/token', {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: new URLSearchParams({
    grant_type: 'authorization_code',
    code: authorizationCode,
    client_id: clientId,
    client_secret: clientSecret,
    redirect_uri: redirectUri
  })
});

// Step 3: Use access token for API requests
const apiResponse = await fetch('https://api.example.com/user/profile', {
  headers: { 'Authorization': `Bearer ${accessToken}` }
});
```

#### 2. Client Credentials Flow (Machine-to-Machine)
**Use Case:** Server-to-server communication, no user involvement

```csharp
// Direct machine authentication and authorization
public class OAuthClientService
{
    private readonly HttpClient _httpClient;
    private readonly IConfiguration _config;

    public async Task<string> GetAccessTokenAsync()
    {
        var tokenRequest = new FormUrlEncodedContent(new[]
        {
            new KeyValuePair<string, string>("grant_type", "client_credentials"),
            new KeyValuePair<string, string>("client_id", _config["OAuth:ClientId"]),
            new KeyValuePair<string, string>("client_secret", _config["OAuth:ClientSecret"]),
            new KeyValuePair<string, string>("scope", "api:read api:write")
        });

        var response = await _httpClient.PostAsync("https://auth.example.com/oauth/token", tokenRequest);
        var content = await response.Content.ReadAsStringAsync();
        var tokenResponse = JsonSerializer.Deserialize<TokenResponse>(content);
        
        return tokenResponse.AccessToken;
    }

    public async Task<T> CallApiAsync<T>(string accessToken, string endpoint)
    {
        _httpClient.DefaultRequestHeaders.Authorization = 
            new AuthenticationHeaderValue("Bearer", accessToken);
        
        var response = await _httpClient.GetAsync($"https://api.example.com/{endpoint}");
        var content = await response.Content.ReadAsStringAsync();
        
        return JsonSerializer.Deserialize<T>(content);
    }
}

public class TokenResponse
{
    [JsonPropertyName("access_token")]
    public string AccessToken { get; set; }
    
    [JsonPropertyName("expires_in")]
    public int ExpiresIn { get; set; }
}
```

### Token Types and Lifecycle

#### Access Tokens
- **Purpose:** Authorize API requests
- **Lifetime:** Short (15 minutes to 1 hour)
- **Scope:** Specific permissions granted

#### Refresh Tokens
- **Purpose:** Obtain new access tokens
- **Lifetime:** Long (days to months)
- **Security:** Must be stored securely, can be revoked
