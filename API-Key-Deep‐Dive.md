## API Key Deep-Dive

### Architecture and Lifecycle

#### 1. Key Generation Process
```
Authenticated User → Dashboard/CLI → Generate Key → Store Securely
```

**Technical Implementation:**
```csharp
// C# implementation for key generation
public class ApiKeyService
{
    private readonly IUserService _userService;
    private readonly IApiKeyRepository _apiKeyRepository;

    public async Task<string> GenerateApiKeyAsync(Guid authenticatedUserId)
    {
        // Verify user is authenticated (Phase 1 complete)
        if (!await _userService.IsUserAuthenticatedAsync(authenticatedUserId))
        {
            throw new UnauthorizedAccessException("User must be authenticated");
        }

        // Generate secure random key
        var keyBytes = new byte[32];
        using (var rng = RandomNumberGenerator.Create())
        {
            rng.GetBytes(keyBytes);
        }
        
        var key = Convert.ToBase64String(keyBytes)
            .Replace("+", "")
            .Replace("/", "")
            .Replace("=", "");
        
        var apiKey = $"ak_{key[..32]}"; // Take first 32 chars
        
        // Store with user association
        await _apiKeyRepository.StoreApiKeyAsync(apiKey, authenticatedUserId);
        
        return apiKey;
    }
}
```

#### 2. Key Validation Process
```csharp
// API request authorization (Phase 2)
public class ApiKeyAuthenticationHandler : AuthenticationHandler<ApiKeyAuthenticationSchemeOptions>
{
    private readonly IApiKeyRepository _apiKeyRepository;
    private readonly IRateLimitService _rateLimitService;

    public async Task<AuthenticationResult> ValidateApiRequestAsync(string apiKey, string requestedResource)
    {
        // Look up key in database
        var keyRecord = await _apiKeyRepository.GetApiKeyRecordAsync(apiKey);
        
        if (keyRecord == null)
        {
            throw new UnauthorizedAccessException("Invalid API key");
        }

        if (keyRecord.IsRevoked)
        {
            throw new UnauthorizedAccessException("API key has been revoked");
        }

        // Check permissions/scopes
        if (!await HasPermissionAsync(keyRecord, requestedResource))
        {
            throw new ForbiddenException("Insufficient permissions");
        }

        // Check rate limits
        if (await _rateLimitService.IsRateLimitedAsync(keyRecord))
        {
            throw new TooManyRequestsException("Rate limit exceeded");
        }

        return AuthenticationResult.Success(keyRecord.UserId);
    }
}
```

### API Key Types and Scoping

#### 1. Full Access Keys
```
sk_live_1234567890abcdef  # Secret key with full account access
pk_live_abcdef1234567890  # Public key with limited read access
```

#### 2. Scoped Keys
```json
{
  "key": "ak_scoped_xyz123",
  "permissions": [
    "read:users",
    "write:orders",
    "read:analytics"
  ],
  "ip_whitelist": ["192.168.1.100", "10.0.0.0/24"],
  "expires_at": "2024-12-31T23:59:59Z"
}
```

#### 3. Resource-Specific Keys
```csharp
// Key limited to specific resources
public class ScopedApiKey
{
    public string Key { get; set; } = "ak_resource_abc789";
    public List<string> Resources { get; set; } = new()
    {
        "projects/project-123",
        "databases/db-456"
    };
    public List<string> AllowedMethods { get; set; } = new() { "GET", "POST" };
    public DateTime? ExpiresAt { get; set; }
}
```