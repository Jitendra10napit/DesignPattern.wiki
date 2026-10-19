<html><head></head><body><p>I'll search for real videos on each login type.</p>
<p>I found videos for most of the login types, but no single video covers all of them. I only saw titles in the search results and haven't watched any of these, so check the upload date before you commit time. Prefer videos on .NET 6 or newer, because older ones use outdated code.</p>
<h2>Videos by login type</h2>

Login type | Video | Why it fits
-- | -- | --
1. OIDC / Entra ID with Angular | How to Secure Your .NET API with Microsoft Entra ID & Angular MSAL! | Your exact stack: Angular MSAL plus a .NET API
  | Angular & Microsoft Login Part 2: Using MSAL Interceptor to Call APIs with User Access Token | The interceptor that attaches the bearer token
2. SAML | Configure ASP.NET Core SAML Single Sign-On (SSO) With EntraID | SAML with Entra as the identity provider
3. JWT + refresh tokens | Angular & .NET - Complete JWT Auth Tutorial (Roles, Refresh Token, Reset Password) | Full login flow in Angular + .NET
  | Angular & .NET Core Refresh Tokens: A Step-by-Step Tutorial | Focus on refresh tokens
4. BFF / cookie | Backend for Frontend for ASP.NET Core Authentication | BFF pattern in .NET
  | Building an API/BFF for your Angular App | BFF with Angular
  | Your Single Page Application needs a Backend for Frontend! | Explains why you want a BFF
5. Federation / social login | How to Add Google Authentication into a ASP.NET Core Application | Google sign-in setup
  | Entra External ID & Angular: Build Your First Secure Login (Hands-On Guide) | Customer sign-in with Angular
6. Windows authentication | ASP.NET Web API using NET 6 C# & Windows authentication | Windows auth in a .NET 6 API
7. Service-to-service | Use Azure Managed Identities and Azure Key Vault to Protect Your .NET API Secrets! | Managed identity plus Key Vault
  | DefaultAzureCredential in 1 minute - Azure SDK for .NET | Quick overview of the credential class
  | Managed Identity vs Service Principal - What's the Difference? | Good for interview questions
8. API key | Api Key Authentication in ASP .NET Core (.NET 9) | Recent, custom handler approach


<h2>Gaps and cautions</h2>
<ul>
<li><strong>mTLS (client certificate):</strong> my search found no clear video, so use the README in the AuthPlayground project, which has the <code>openssl</code> and <code>curl</code> steps.</li>
<li><strong>SAML:</strong> many SAML videos are from vendors who sell a SAML module. They teach the concepts, but you may not need their product.</li>
<li><strong>Client credentials flow:</strong> I didn't find a dedicated video. The managed identity videos above cover the same idea, and the interview notes explain the flow.</li>
</ul>
<h2>Suggested watching order for interviews</h2>
<ol>
<li>The Entra ID + Angular MSAL video (covers most real-world questions).</li>
<li>A BFF video (shows architect-level thinking).</li>
<li>The managed identity video (service-to-service).</li>
<li>The JWT + refresh token video (a common interview topic).</li>
</ol>
<p>I can also search for English-only or shorter videos, or find official Microsoft Learn labs for any one method.</p>
<p>Sources: <a href="https://www.youtube.com/results?search_query=angular+msal+entra+id+asp.net+core+api">YouTube search results</a></p></body></html>I'll search for real videos on each login type.

I found videos for most of the login types, but no single video covers all of them. I only saw titles in the search results and haven't watched any of these, so check the upload date before you commit time. Prefer videos on .NET 6 or newer, because older ones use outdated code.

## Videos by login type

| Login type | Video | Why it fits |
|---|---|---|
| **1. OIDC / Entra ID with Angular** | [[How to Secure Your .NET API with Microsoft Entra ID & Angular MSAL!](https://www.youtube.com/watch?v=u41YYmlxr6k)](https://www.youtube.com/watch?v=u41YYmlxr6k) | Your exact stack: Angular MSAL plus a .NET API |
| | [[Angular & Microsoft Login Part 2: Using MSAL Interceptor to Call APIs with User Access Token](https://www.youtube.com/watch?v=xDkvoAV55F4)](https://www.youtube.com/watch?v=xDkvoAV55F4) | The interceptor that attaches the bearer token |
| **2. SAML** | [[Configure ASP.NET Core SAML Single Sign-On (SSO) With EntraID](https://www.youtube.com/watch?v=WI4SMSnw1wI)](https://www.youtube.com/watch?v=WI4SMSnw1wI) | SAML with Entra as the identity provider |
| **3. JWT + refresh tokens** | [[Angular & .NET - Complete JWT Auth Tutorial (Roles, Refresh Token, Reset Password)](https://www.youtube.com/watch?v=onDirBCVed8)](https://www.youtube.com/watch?v=onDirBCVed8) | Full login flow in Angular + .NET |
| | [[Angular & .NET Core Refresh Tokens: A Step-by-Step Tutorial](https://www.youtube.com/watch?v=jeVKIMVAc4A)](https://www.youtube.com/watch?v=jeVKIMVAc4A) | Focus on refresh tokens |
| **4. BFF / cookie** | [[Backend for Frontend for ASP.NET Core Authentication](https://www.youtube.com/watch?v=VWTdOAi6Yic)](https://www.youtube.com/watch?v=VWTdOAi6Yic) | BFF pattern in .NET |
| | [[Building an API/BFF for your Angular App](https://www.youtube.com/watch?v=qQUJU6m1wkk)](https://www.youtube.com/watch?v=qQUJU6m1wkk) | BFF with Angular |
| | [[Your Single Page Application needs a Backend for Frontend!](https://www.youtube.com/watch?v=XsTqTzomHiY)](https://www.youtube.com/watch?v=XsTqTzomHiY) | Explains why you want a BFF |
| **5. Federation / social login** | [[How to Add Google Authentication into a ASP.NET Core Application](https://www.youtube.com/watch?v=6nQf76HF20A)](https://www.youtube.com/watch?v=6nQf76HF20A) | Google sign-in setup |
| | [[Entra External ID & Angular: Build Your First Secure Login (Hands-On Guide)](https://www.youtube.com/watch?v=DZdF2Cp9OHs)](https://www.youtube.com/watch?v=DZdF2Cp9OHs) | Customer sign-in with Angular |
| **6. Windows authentication** | [[ASP.NET Web API using NET 6 C# & Windows authentication](https://www.youtube.com/watch?v=3B9DT0ryQoQ)](https://www.youtube.com/watch?v=3B9DT0ryQoQ) | Windows auth in a .NET 6 API |
| **7. Service-to-service** | [[Use Azure Managed Identities and Azure Key Vault to Protect Your .NET API Secrets!](https://www.youtube.com/watch?v=OeYx4vUs1vw)](https://www.youtube.com/watch?v=OeYx4vUs1vw) | Managed identity plus Key Vault |
| | [[DefaultAzureCredential in 1 minute - Azure SDK for .NET](https://www.youtube.com/watch?v=PddY3zGXSXA)](https://www.youtube.com/watch?v=PddY3zGXSXA) | Quick overview of the credential class |
| | [[Managed Identity vs Service Principal - What's the Difference?](https://www.youtube.com/watch?v=UKdUVWJhEQ0)](https://www.youtube.com/watch?v=UKdUVWJhEQ0) | Good for interview questions |
| **8. API key** | [[Api Key Authentication in ASP .NET Core (.NET 9)](https://www.youtube.com/watch?v=RPd1md_9oRM)](https://www.youtube.com/watch?v=RPd1md_9oRM) | Recent, custom handler approach |

## Gaps and cautions

- **mTLS (client certificate):** my search found no clear video, so use the README in the AuthPlayground project, which has the `openssl` and `curl` steps.
- **SAML:** many SAML videos are from vendors who sell a SAML module. They teach the concepts, but you may not need their product.
- **Client credentials flow:** I didn't find a dedicated video. The managed identity videos above cover the same idea, and the interview notes explain the flow.

## Suggested watching order for interviews

1. The Entra ID + Angular MSAL video (covers most real-world questions).
2. A BFF video (shows architect-level thinking).
3. The managed identity video (service-to-service).
4. The JWT + refresh token video (a common interview topic).

I can also search for English-only or shorter videos, or find official Microsoft Learn labs for any one method.

Sources: [[YouTube search results](https://www.youtube.com/results?search_query=angular+msal+entra+id+asp.net+core+api)](https://www.youtube.com/results?search_query=angular+msal+entra+id+asp.net+core+api)




<html><head></head><body><h1>OIDC, OAuth 2.0 and Entra ID with Angular</h1>
<h2>1. How the three pieces relate</h2>
<pre><code>┌────────────────────────────────────────────────────────────┐
│  IDENTITY PROVIDER (IdP): Microsoft Entra ID               │
│  = the actual server and product that logs users in        │
│                                                            │
│   ┌────────────────────────────────────────────────────┐   │
│   │  OpenID Connect (OIDC)  = WHO is the user?         │   │
│   │  adds: ID token, userinfo, openid/profile scopes   │   │
│   │   ┌────────────────────────────────────────────┐   │   │
│   │   │  OAuth 2.0  = WHAT may the app access?     │   │   │
│   │   │  gives: access token, refresh token, scopes│   │   │
│   │   └────────────────────────────────────────────┘   │   │
│   └────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
</code></pre>

  | OAuth 2.0 | OIDC | Entra ID (IdP)
-- | -- | -- | --
What it is | A framework (rules) | A layer on top of OAuth 2.0 | The product that implements both
Answers | "May this app call this API?" | "Who just logged in?" | Holds users, passwords, MFA, keys
Token it gives | Access token (for the API) | ID token (for the app) | Issues and signs both
Used by | The API | The Angular app | Everyone trusts it


<h2>4. Setup in Entra ID (two registrations)</h2>
<ol>
<li><strong>API registration:</strong> <em>Expose an API</em> → Application ID URI <code>api://&lt;api-id&gt;</code> → add scope <code>access_as_user</code>.</li>
<li><strong>SPA registration:</strong> platform <em>Single-page application</em>, redirect URI <code>http://localhost:4200</code>. Under <em>API permissions</em>, add the API's scope.</li>
</ol>
<h2>5. Angular (MSAL) side</h2>
<pre><code class="language-ts">// app.config.ts
const msalInstance = new PublicClientApplication({
  auth: {
    clientId: '&lt;spa-client-id&gt;',
    authority: 'https://login.microsoftonline.com/&lt;tenant-id&gt;',
    redirectUri: 'http://localhost:4200',
  },
});

MsalModule.forRoot(
  msalInstance,
  { interactionType: InteractionType.Redirect,
    authRequest: { scopes: ['openid', 'profile', 'api://&lt;api-id&gt;/access_as_user'] } },
  { interactionType: InteractionType.Redirect,
    protectedResourceMap: new Map([
      ['https://localhost:7001/api', ['api://&lt;api-id&gt;/access_as_user']],
    ]) });
// MsalInterceptor attaches the access token to calls going to /api
// MsalGuard on routes forces login
</code></pre>
<p>MSAL generates the PKCE values, handles the redirect, stores tokens and refreshes them silently, so you write no OAuth code yourself.</p>
<h2>6. .NET API side</h2>
<pre><code class="language-csharp">builder.Services.AddMicrosoftIdentityWebApiAuthentication(builder.Configuration); // AzureAd section
// appsettings.json: "AzureAd": { "Instance", "TenantId", "ClientId": "&lt;api-id&gt;", "Audience": "api://&lt;api-id&gt;" }

[Authorize]
[RequiredScope("access_as_user")]      // OAuth 2.0 scope check
[HttpGet("api/orders")]
public IActionResult Get() =&gt; Ok(User.Identity!.Name);
</code></pre>
<p>The API never calls Entra on each request. It downloads Entra's public keys once (JWKS), caches them, and verifies the signature locally.</p>
<h2>7. Memory trick</h2>
<blockquote>
<p><strong>IdP = the bank. OAuth 2.0 = the key card (access token) that opens one door. OIDC = the ID badge (ID token) that says who you are. PKCE = a secret handshake so nobody else can use your receipt.</strong></p>
</blockquote>
<h2>8. 30-second interview answer</h2>
<blockquote>
<p>"Entra ID is the identity provider. It implements OAuth 2.0 for authorization and OpenID Connect for authentication. In Angular, MSAL starts the Authorization Code flow with PKCE: the user logs in at Entra with MFA, Angular receives a code and swaps it for an ID token, an access token and a refresh token. The ID token tells Angular who the user is. The access token goes to my .NET API as a Bearer token, and the API validates the signature, issuer, audience, expiry and scope. The API never sees the password and never calls Entra per request."</p>
</blockquote>
<p>I can add this to your interview notes doc, with a drawn version of the flow diagram like the whiteboard one.</p></body></html>