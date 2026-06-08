# Authentication & Security
## AKSiQ Interview Prep — JD: OAuth2, OKTA, ASP.NET Identity, OWASP

---

## Q1: Authentication vs Authorization

| Concept | What | Example |
|---------|------|---------|
| **Authentication** (AuthN) | WHO are you? | Login with username/password → "You are Adnan" |
| **Authorization** (AuthZ) | WHAT can you do? | "Adnan has role Admin → can delete users" |

```
Request → [Authentication middleware] → [Authorization middleware] → Controller
           "Is token valid?"             "Does user have permission?"
```

---

## Q2: JWT (JSON Web Token) — How It Works

**What:** A token that contains user info, signed by the server. Client sends it with every request.

```
JWT Structure:
header.payload.signature

Header:  { "alg": "HS256", "typ": "JWT" }
Payload: { "sub": "adnan", "role": "Admin", "exp": 1717200000 }
Signature: HMACSHA256(header + "." + payload, secret_key)
```

### JWT Flow

```
1. User sends:  POST /api/auth/login { email, password }
2. Server validates credentials
3. Server creates JWT token
4. Server returns:  { "token": "eyJhbG...", "refreshToken": "abc123" }
5. Client stores token (localStorage or httpOnly cookie)
6. Client sends with every request:  Authorization: Bearer eyJhbG...
7. Server validates token signature on each request
```

### JWT Implementation in .NET

```csharp
// Program.cs — Configure JWT authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
        };
    });

// Generate JWT Token
public class TokenService
{
    public string GenerateToken(User user)
    {
        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim(ClaimTypes.Role, user.Role)
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(15), // Short-lived!
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### Access Token + Refresh Token Pattern

```
Access Token:  Short-lived (15 min). Sent with every request.
Refresh Token: Long-lived (7 days). Stored securely. Used to get new access token.

Flow when access token expires:
1. Client sends request → 401 Unauthorized (token expired)
2. Client sends refresh token → POST /api/auth/refresh
3. Server validates refresh token → issues new access token
4. Client retries original request with new token
```

---

## Q3: OAuth2 — What and How

**What:** A protocol that lets users login with their existing accounts (Google, Microsoft, OKTA) instead of creating a new username/password.

### OAuth2 Flow (Authorization Code)

```
1. User clicks "Login with Google"
2. App redirects user to Google's login page
3. User logs in at Google
4. Google redirects back to your app with an AUTHORIZATION CODE
5. Your server exchanges the code for an ACCESS TOKEN (server-to-server)
6. Your server uses the access token to get user info from Google
7. Your server creates a session/JWT for the user
```

### OAuth2 Roles

| Role | What | Example |
|------|------|---------|
| **Resource Owner** | The user | Adnan |
| **Client** | Your application | AKSiQ web app |
| **Authorization Server** | Issues tokens | Google, OKTA, Azure AD |
| **Resource Server** | Has the protected data | Google's user info API |

---

## Q4: OKTA Integration (JD specifically mentions this)

**What:** OKTA is an identity provider (IdP) — handles login, SSO, MFA for your app. You don't build auth yourself.

```csharp
// Program.cs — Add OKTA authentication
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = OktaDefaults.ApiAuthenticationScheme;
    options.DefaultChallengeScheme = OktaDefaults.ApiAuthenticationScheme;
})
.AddOktaWebApi(new OktaWebApiOptions
{
    OktaDomain = builder.Configuration["Okta:Domain"],
    AuthorizationServerId = builder.Configuration["Okta:AuthorizationServerId"],
    Audience = builder.Configuration["Okta:Audience"]
});
```

**Why companies use OKTA:**
- Single Sign-On (SSO) — users log in once, access all company apps
- Multi-Factor Authentication (MFA) built-in
- User management dashboard (HR can add/remove users)
- Compliance requirements (banking/finance — AKSiQ's industry!)

**Your answer:** "While I haven't used OKTA specifically, I've implemented OAuth2 and JWT-based authentication. OKTA is an identity provider that implements OAuth2/OIDC protocols, so the integration pattern is the same — configure the OIDC middleware, validate tokens, and map claims to roles."

---

## Q5: OpenID Connect (OIDC)

**What:** A layer ON TOP of OAuth2 that adds user identity. OAuth2 = authorization (what can you do), OIDC = authentication (who are you).

```
OAuth2: "Here's a token to access photos on Google Drive"
OIDC:   "Here's a token AND here's who the user is (name, email, picture)"

OIDC adds an ID Token (JWT) that contains user info.
```

```csharp
// OIDC configuration in .NET
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(options =>
{
    options.Authority = "https://your-okta-domain.okta.com";
    options.ClientId = "your-client-id";
    options.ClientSecret = "your-client-secret";
    options.ResponseType = "code";
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.Scope.Add("email");
});
```

---

## Q6: Role-Based vs Claims-Based Authorization

```csharp
// ROLE-BASED: Simple — user has a role
[Authorize(Roles = "Admin")]
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id) { }

[Authorize(Roles = "Admin,Manager")] // Either role
public async Task<IActionResult> Approve(int id) { }

// CLAIMS-BASED: More flexible — user has specific claims
[Authorize(Policy = "CanEditOrders")]
public async Task<IActionResult> Edit(int id) { }

// Register policy in Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanEditOrders", policy =>
        policy.RequireClaim("permission", "orders:edit"));

    options.AddPolicy("SeniorEmployee", policy =>
        policy.RequireAssertion(context =>
        {
            var joinDate = context.User.FindFirst("joinDate")?.Value;
            return DateTime.Parse(joinDate) < DateTime.UtcNow.AddYears(-2);
        }));
});
```

---

## Q7: OWASP Top 10 — Security Vulnerabilities

| # | Vulnerability | How to Prevent |
|---|-------------|---------------|
| 1 | **SQL Injection** | Always use parameterized queries. NEVER concatenate user input into SQL. |
| 2 | **Broken Authentication** | JWT with short expiry, refresh tokens, rate limit login, MFA |
| 3 | **Sensitive Data Exposure** | HTTPS always, encrypt at rest, never log passwords/tokens |
| 4 | **XSS (Cross-Site Scripting)** | Encode output, Content Security Policy header, validate input |
| 5 | **Broken Access Control** | Check permissions on EVERY endpoint, not just UI |
| 6 | **Security Misconfiguration** | Disable debug in production, remove default credentials |
| 7 | **CSRF** | Anti-forgery tokens, SameSite cookies |
| 8 | **Insecure Deserialization** | Validate types, avoid BinaryFormatter |
| 9 | **Using Components with Vulnerabilities** | Keep NuGet packages updated, scan with tools |
| 10 | **Insufficient Logging** | Log auth failures, access violations, suspicious activity |

### SQL Injection Example

```csharp
// VULNERABLE — NEVER do this!
var sql = $"SELECT * FROM Users WHERE Email = '{userInput}'";
// If userInput = "'; DROP TABLE Users;--" → DISASTER

// SAFE — parameterized query
var sql = "SELECT * FROM Users WHERE Email = @Email";
var user = await connection.QueryFirstAsync<User>(sql, new { Email = userInput });

// SAFE — EF Core (always parameterized)
var user = await _context.Users.FirstOrDefaultAsync(u => u.Email == userInput);
```

### XSS Prevention

```csharp
// BAD — renders user HTML directly
<p>@Html.Raw(userComment)</p>  // If comment contains <script>alert('hacked')</script> → XSS!

// GOOD — Razor auto-encodes by default
<p>@userComment</p>  // <script> becomes &lt;script&gt; — safe

// API response headers
app.Use(async (context, next) =>
{
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    context.Response.Headers.Add("Content-Security-Policy", "default-src 'self'");
    await next();
});
```

---

## Q8: Rate Limiting (ASP.NET Core 7+)

```csharp
// Program.cs
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("fixed", config =>
    {
        config.PermitLimit = 100;          // 100 requests
        config.Window = TimeSpan.FromMinutes(1); // per minute
        config.QueueLimit = 0;             // don't queue, reject immediately
    });

    options.RejectionStatusCode = 429; // Too Many Requests
});

app.UseRateLimiter();

// Apply to specific endpoint
[EnableRateLimiting("fixed")]
[HttpPost("login")]
public async Task<IActionResult> Login(LoginRequest request) { }
```

---

## Q9: CORS (Cross-Origin Resource Sharing)

**What:** Browser blocks API calls from a different domain by default. CORS tells the browser which domains are allowed.

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins("https://app.aksiq.com", "http://localhost:4200")
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials();
    });
});

app.UseCors("AllowFrontend");
```

---

## Q10: Secrets Management

```csharp
// NEVER do this — secrets in code
var connectionString = "Server=prod;Password=SuperSecret123";

// GOOD — use environment-specific configuration
// appsettings.Development.json (local)
// Azure Key Vault (production)
// User Secrets (developer machine)

// Development: dotnet user-secrets set "Jwt:Key" "my-secret-key"
// Production: Azure Key Vault
builder.Configuration.AddAzureKeyVault(
    new Uri("https://aksiq-vault.vault.azure.net/"),
    new DefaultAzureCredential());
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| JWT | header.payload.signature — short-lived (15min) + refresh token (7 days) |
| OAuth2 | Protocol for authorization — login with Google/OKTA/Azure AD |
| OIDC | OAuth2 + identity (who the user IS) — adds ID token |
| OKTA | Identity provider — handles SSO, MFA, user management |
| Roles vs Claims | Roles = simple (Admin/User), Claims = flexible (permission-based) |
| SQL Injection | ALWAYS parameterized queries |
| XSS | Encode output, CSP headers |
| Rate Limiting | 429 Too Many Requests, fixed window or sliding window |
| CORS | Allow specific origins, not * in production |
| Secrets | Never in code — use User Secrets (dev), Key Vault (prod) |
