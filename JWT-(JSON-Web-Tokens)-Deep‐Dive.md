## JWT (JSON Web Tokens) Deep-Dive

### Structure and Components

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

[Header].[Payload].[Signature]
```

#### 1. Header
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

#### 2. Payload (Claims)
```json
{
  "sub": "1234567890",     // Subject (user ID)
  "name": "John Doe",      // Custom claim
  "iat": 1516239022,       // Issued at
  "exp": 1516242622,       // Expiration
  "scope": "read:profile write:data"
}
```

#### 3. Signature
```javascript
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

### JWT Authentication vs Authorization

#### Authentication Context (Token Generation)
```csharp
// User authenticates → JWT issued
public class JwtService
{
    private readonly IConfiguration _config;
    private readonly SymmetricSecurityKey _key;

    public JwtService(IConfiguration config)
    {
        _config = config;
        _key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Secret"]));
    }

    public string GenerateJWT(Guid authenticatedUserId, List<string> permissions)
    {
        var claims = new List<Claim>
        {
            new Claim(JwtRegisteredClaimNames.Sub, authenticatedUserId.ToString()),
            new Claim(JwtRegisteredClaimNames.Iat, 
                new DateTimeOffset(DateTime.UtcNow).ToUnixTimeSeconds().ToString(), 
                ClaimValueTypes.Integer64),
            new Claim("scope", string.Join(" ", permissions))
        };

        var credentials = new SigningCredentials(_key, SecurityAlgorithms.HmacSha256);
        var tokenDescriptor = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(claims),
            Expires = DateTime.UtcNow.AddHours(1),
            SigningCredentials = credentials
        };

        var tokenHandler = new JwtSecurityTokenHandler();
        var token = tokenHandler.CreateToken(tokenDescriptor);
        
        return tokenHandler.WriteToken(token);
    }
}
```

#### Authorization Context (Token Validation)
```csharp
// API request → JWT validated
public class JwtValidationService
{
    private readonly IConfiguration _config;
    private readonly SymmetricSecurityKey _key;

    public JwtValidationService(IConfiguration config)
    {
        _config = config;
        _key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Secret"]));
    }

    public ClaimsPrincipal ValidateJWT(string token, string requiredScope)
    {
        var tokenHandler = new JwtSecurityTokenHandler();
        
        try
        {
            var validationParameters = new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = _key,
                ValidateIssuer = false,
                ValidateAudience = false,
                ClockSkew = TimeSpan.Zero
            };

            var principal = tokenHandler.ValidateToken(token, validationParameters, out var validatedToken);
            
            // Check scope
            var scopeClaim = principal.FindFirst("scope")?.Value;
            if (string.IsNullOrEmpty(scopeClaim))
            {
                throw new SecurityTokenValidationException("No scope claim found");
            }

            var tokenScopes = scopeClaim.Split(' ');
            if (!tokenScopes.Contains(requiredScope))
            {
                throw new SecurityTokenValidationException("Insufficient permissions");
            }

            return principal;
        }
        catch (Exception ex)
        {
            throw new SecurityTokenValidationException("Invalid token", ex);
        }
    }
}
```
