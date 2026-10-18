# Authentication Mechanisms: Interview Notes

Oct 18, 2026 · @Jitendra Napit

## 1. The big picture

Pick the login mechanism from four facts: who the caller is, where the code runs, who owns the identity, and how fast access must be revocable.

- **Authentication** answers who you are. **Authorization** answers what you may do. In ASP.NET Core that is `UseAuthentication()` then `UseAuthorization()`, in that order.
- **Who is the caller?** A human in a browser, a mobile app, or another service (no human).
- **Where does it run?** Same-site web app, SPA on another domain, native app, backend job.
- **Who owns the identity?** Your own user table, or a corporate/social identity provider (IdP) such as Microsoft Entra ID or Google.
- **How fast must access be revoked?** Instantly (server session) or within minutes (short-lived token).

**30-second opening answer to memorise:**

> "I treat authentication as three separate problems. For humans in a browser I use an identity provider with OpenID Connect and a secure session cookie. For APIs I validate short-lived bearer tokens. For service-to-service calls I use machine identities, such as managed identity or client credentials, so no secret lives in code. I pick per caller, not one mechanism for everything."

## 2. Browser and UI logins

For a browser, the safest pattern is OpenID Connect (OIDC) with a server-held session, because tokens never reach JavaScript.

### A. Session cookie (server-rendered or same-site apps)

1. User posts credentials (or returns from an IdP).
2. Server verifies them and creates a session, then sends an encrypted cookie: `HttpOnly`, `Secure`, `SameSite=Lax`.
3. The browser attaches the cookie to every request; the server decrypts it into the user.
4. Logout deletes the cookie or the server-side session, so revocation is immediate.

**Say:** simple and instantly revocable, but you must handle CSRF (SameSite plus anti-forgery tokens), and multiple server instances need a shared session store or shared Data Protection keys.

### B. SPA (Angular/React) with OIDC Authorization Code + PKCE

1. The SPA generates a random `code_verifier` and sends its hash (`code_challenge`) to the IdP's authorize endpoint.
2. The user signs in at the IdP (MFA, conditional access happen there).
3. The IdP redirects back with a one-time authorization `code`.
4. The SPA exchanges the code plus the original `code_verifier` for an ID token, access token and refresh token.
5. The SPA calls the API with `Authorization: Bearer <access token>`.

**Say:** PKCE stops a stolen code from being redeemed, which is why the old Implicit flow is deprecated. In Angular this is MSAL (`@azure/msal-angular`) or `angular-oauth2-oidc`.

### C. Backend-for-frontend (BFF), the pattern to name as an architect

The SPA never holds tokens. A thin .NET backend does the OIDC dance, keeps tokens server-side, and gives the browser only an `HttpOnly` session cookie. API calls go through the BFF, which attaches the access token.

| Choice | Where tokens live | Main risk | Use when |
| --- | --- | --- | --- |
| Session cookie | Server | CSRF | Same-site web app |
| SPA with MSAL | Browser memory | XSS can steal tokens | Simple SPA, low sensitivity |
| BFF + cookie | Server | CSRF (mitigated by SameSite) | Sensitive or regulated SPA |

**Token storage rule:** avoid `localStorage` for tokens. Prefer server-side (BFF), or memory only plus a short lifetime.

## 3. The .NET side

In ASP.NET Core every mechanism is a named authentication scheme, and each endpoint chooses which scheme(s) it accepts. The AuthPlayground project demonstrates this.

| Mechanism | .NET building block | Key detail to mention |
| --- | --- | --- |
| Cookie login | `AddIdentity` + `SignInManager.PasswordSignInAsync` | Password hashing, lockout, `HttpOnly` cookie, shared Data Protection keys across instances |
| JWT bearer | `AddJwtBearer` + a token service | Validate issuer, audience, signature, expiry; 15-minute access token |
| Refresh tokens | Table of refresh tokens | **Rotate** on every use; a reused old token means theft, so revoke the family |
| External login | `AddGoogle` / `AddMicrosoftAccount` | Link external login to a local user in `AspNetUserLogins` |
| Entra ID validation | `Microsoft.Identity.Web` | The API only validates tokens; it never sees passwords |
| API key | Custom `AuthenticationHandler` | Constant-time compare; store hashed; template for any custom scheme |
| Client certificate | `AddCertificate` | Validate the chain and revocation, not just the thumbprint |
| Windows auth | `AddNegotiate` | Intranet only; Kerberos/NTLM |

### Authorization is a separate layer

- **Roles:** coarse (`Admin`, `User`).
- **Policies and claims:** `RequireClaim`, `RequireAssertion`, custom `IAuthorizationRequirement`.
- **Resource-based:** "can this user edit *this* order?" using `IAuthorizationService` inside the handler.
- **Scopes:** for delegated API access, check the `scp` claim (`[RequiredScope]` in Microsoft.Identity.Web).

### JWT details interviewers probe

- **HS256 vs RS256:** HS256 shares one secret between issuer and verifier. RS256 signs with a private key; services verify with the public key from a JWKS endpoint, so they cannot mint tokens.
- **Revocation:** short expiry plus revoking the refresh token. For instant revocation, keep a `jti` denylist or use token introspection.
- **Clock skew:** the default is 5 minutes; reduce it for short-lived tokens.
- **Multiple schemes on one endpoint:** `[Authorize(AuthenticationSchemes = "Identity.Application,Bearer")]`.

## 4. Azure

On Azure, delegate identity to Microsoft Entra ID so your code handles tokens, not passwords or secrets.

### Entra ID app registrations (two apps for an SPA plus API)

1. **API app registration:** under *Expose an API*, set the Application ID URI (`api://<client-id>`) and add a scope such as `access_as_user`.
2. **SPA app registration:** platform *Single-page application*, redirect URI such as `http://localhost:4200`. Under *API permissions*, grant the API's scope.
3. **Angular:** MSAL signs the user in (Authorization Code + PKCE) and requests a token for `api://<client-id>/access_as_user`. `MsalInterceptor` attaches it to API calls.
4. **.NET API:** `AddMicrosoftIdentityWebApi(config)` validates signature, issuer, audience and expiry; `[RequiredScope]` checks the scope.
5. **Authorization:** use **app roles** or **security groups** from Entra, not hard-coded user lists.

### Azure services to name

| Need | Azure answer | Why |
| --- | --- | --- |
| Workforce SSO | Microsoft Entra ID | MFA, conditional access, joiner/leaver handled centrally |
| Customer sign-up and social login | Entra External ID (successor to Azure AD B2C) | Hosted flows, Google/Facebook federation |
| Service calls Azure resource | **Managed identity** | No secret to store or rotate |
| Secrets and certificates | **Key Vault** | Central rotation and audit |
| Quick auth on App Service | App Service Authentication ("Easy Auth") | Offloads sign-in to the platform; app reads identity from headers |
| Edge protection and token checks | API Management `validate-jwt` policy | Reject bad tokens before the backend |
| Mutual TLS from clients | App Service client certificates (cert arrives in `X-ARR-ClientCert`) | Needs `AddCertificateForwarding` in .NET |

### Points that show seniority

- Prefer **managed identity** over client secrets; use a federated credential for CI/CD instead of a stored secret.
- **Conditional access** (MFA, device compliance, location) is enforced at Entra, so the API needs no code for it.
- Validate the **audience** on every API, because a token for one API must not work on another.
- Cache the signing keys (JWKS) and handle key rollover; the library does this for you.

## 5. SSO and federation

Single sign-on means the user authenticates once at an identity provider (IdP), and many applications trust that result instead of each holding a password.

| Protocol | Carries | Typical use | Format |
| --- | --- | --- | --- |
| **OAuth 2.0** | Authorization (access tokens) | Let an app call an API on a user's behalf | Opaque or JWT access token |
| **OpenID Connect (OIDC)** | Authentication (who the user is) on top of OAuth 2.0 | Modern web, SPA, mobile SSO | JWT ID token |
| **SAML 2.0** | Authentication and attributes | Older enterprise SaaS and ADFS integrations | XML assertion |
| **WS-Federation** | Older Microsoft federation | Legacy .NET Framework apps | XML |

**How SSO feels to the user:** open app A, get redirected to the IdP, sign in with MFA. Open app B, get redirected to the same IdP, and the IdP's own session cookie signs you in with no prompt.

### Ways to set it up

- **Social login (Google, Microsoft, GitHub):** `AddGoogle()` or `AddMicrosoftAccount()`; the app finds or creates a local user and links the external login.
- **Enterprise SSO:** your app is an OIDC client of the customer's IdP (Entra, Okta, Ping). For many tenants, use a multi-tenant app registration or an identity broker.
- **Identity broker (Keycloak, Auth0, Duende IdentityServer, Entra External ID):** your apps talk OIDC to one broker; the broker federates to Google, SAML IdPs and Active Directory. This keeps provider-specific logic out of every app.
- **On-premises Active Directory:** Entra Connect syncs identities to the cloud, or ADFS federates them.

### Gotchas worth mentioning

- **Account linking:** the same email from two providers. Link only when the email is verified, or you open an account-takeover hole.
- **Logout:** local logout does not end the IdP session. Use OIDC front-channel or back-channel logout for real single sign-out.
- **Redirect URIs:** register exact URLs, since open redirects are a classic attack.
- **Tenant and issuer validation:** in a multi-tenant app, validate the `tid`/issuer against an allow-list.

## 6. Service-to-service calls

When no human is present, the caller is a workload, so give it its own identity and short-lived credentials instead of a shared password.

| Mechanism | How it works | Strength | Weakness | Choose when |
| --- | --- | --- | --- | --- |
| **Managed identity** (Azure) | Platform issues the workload a token; no secret stored | No secret to leak or rotate | Azure only | Azure service calling Azure or Entra-protected APIs |
| **OAuth 2.0 client credentials** | Service sends client ID plus secret or certificate to the IdP, gets an access token | Standard, scoped, short-lived | Client secret must be protected | Service to your own API, any cloud |
| **Mutual TLS (mTLS)** | Both sides present X.509 certificates in the TLS handshake | Very strong, no bearer token to steal | Certificate lifecycle work | High-security or zero-trust internal traffic |
| **On-Behalf-Of (OBO)** | API A exchanges the user's token for a token to call API B as that user | Keeps user identity through the chain | More moving parts | Chain of APIs acting for a user |
| **API key** | Static secret in a header | Trivial to adopt | No identity, no expiry, leaks easily | Low-risk partner or public APIs only |
| **Workload identity federation** | CI/CD or Kubernetes pod trades its own token for a cloud token | No stored secret | Setup effort | GitHub Actions or AKS calling Azure |

### Client credentials flow in steps

1. Service A is registered as an app in Entra and given an app role on API B.
2. A requests a token from the IdP: `grant_type=client_credentials`, `scope=api://<api-b>/.default`.
3. The IdP returns an access token whose `roles` claim lists A's app roles.
4. A calls B with `Authorization: Bearer <token>`.
5. B validates signature, audience and the `roles` claim. It checks **roles**, not scopes, because no user is delegating.

### Architect talking points

- **Delegated vs application permissions:** scopes (`scp`) mean a user delegated access; roles (`roles`) mean the app itself has access.
- **Validate at the gateway and again in each service.** A gateway such as API Management or YARP rejects bad tokens early, but internal services should not trust the network (zero trust).
- **Do not forward the user's token blindly** across many services; use OBO or a purpose-built token so audience and scope stay correct.
- **Service mesh:** in Kubernetes, a mesh (Istio, Linkerd) can enforce mTLS between pods automatically.
- **In .NET:** `Microsoft.Identity.Web` plus `IDownstreamApi`, or `DefaultAzureCredential` for Azure resources.

## 7. Cross-cutting concerns (what separates staff from senior)

A good answer names the threat each control addresses, not just the control.

| Threat | Applies to | Mitigation |
| --- | --- | --- |
| CSRF | Cookies | `SameSite`, anti-forgery tokens, custom header checks |
| XSS token theft | Tokens in browser storage | BFF with `HttpOnly` cookie, Content Security Policy, short token life |
| Token replay or theft | Bearer tokens | Short expiry, TLS only, refresh-token rotation with reuse detection, sender-constrained tokens (DPoP or mTLS) |
| Brute force and credential stuffing | Password login | Lockout, rate limiting, MFA, breached-password checks |
| Confused deputy | Multi-API systems | Validate audience on every API; use OBO, not token forwarding |
| Leaked secrets | API keys, client secrets | Key Vault, managed identity, rotation, secret scanning in CI |
| Open redirect and redirect URI abuse | OAuth/OIDC | Exact-match registered redirect URIs, `state` and `nonce` validation |
| Privilege creep | Roles | Least privilege, access reviews, groups mapped to roles |

### Design decisions to state out loud

- **Buy, do not build, the identity provider** (Entra, Auth0, Keycloak) unless you have a clear reason; password storage, MFA and recovery are expensive to get right.
- **Token lifetime is a trade-off:** shorter means less exposure but more refresh traffic. A common starting point is a 5 to 15 minute access token and a refresh token of days.
- **Revocation strategy** must be explicit: server sessions (instant), short tokens (minutes), or introspection and denylists (near-instant, with a lookup cost).
- **Key management:** asymmetric signing, a JWKS endpoint, planned key rotation.
- **MFA and passwordless:** enforce at the IdP; mention passkeys (FIDO2/WebAuthn) as the direction of travel.
- **Observability and audit:** log sign-ins, failures, token refresh and permission changes with a correlation ID; never log tokens or passwords.
- **Zero trust:** authenticate and authorize every hop, not just the edge.
- **Testing:** unit-test authorization handlers; integration-test with `WebApplicationFactory` and a test authentication scheme.

## 8. Decision table, sample answers and a whiteboard script

### Which mechanism for which situation

| Situation | Choose | One-line reason |
| --- | --- | --- |
| Server-rendered web app, same site | Session cookie (ASP.NET Core Identity) | Simple and instantly revocable |
| SPA plus your own API | OIDC Authorization Code + PKCE, or BFF | No tokens in `localStorage` with the BFF |
| Employees, enterprise SSO | Microsoft Entra ID | MFA and conditional access centralised |
| Customers, social sign-in | Entra External ID or Auth0 with Google/Facebook | Offload password handling |
| Mobile app | OIDC Authorization Code + PKCE with system browser | Never embed credentials in the app |
| Azure service calling Azure | Managed identity | No secret exists |
| Service calling your API (any cloud) | OAuth client credentials | Standard, scoped, short-lived |
| Service acting for a user across APIs | On-Behalf-Of | Preserves user identity and audience |
| Strict machine-to-machine security | mTLS | Strongest, no bearer token |
| Partner or public low-risk API | API key plus rate limits | Easy to adopt |
| Legacy intranet app | Windows authentication | Zero friction inside the domain |

### Sample answers

- **"Cookies or JWT?"** Cookies for same-site browser apps because they are revocable and the browser protects them with `HttpOnly`. JWT for APIs, mobile and cross-domain. A JWT cannot be revoked early, so I keep access tokens short and rotate refresh tokens.
- **"How do you secure an Angular app with a .NET API on Azure?"** Entra ID with two app registrations. Angular uses MSAL with Authorization Code + PKCE. The API validates the bearer token with Microsoft.Identity.Web, checks scope and audience, and authorizes by app roles. Secrets live in Key Vault, and the API reaches Azure resources through managed identity.
- **"How do two microservices authenticate?"** Each has its own identity. In Azure, managed identity gets a token; elsewhere, OAuth client credentials. The receiver validates audience and role. For user context I use On-Behalf-Of. Inside the cluster a mesh can add mTLS.
- **"Where do you store tokens in a SPA?"** Best is a BFF that keeps tokens server-side. Otherwise memory only, with short lifetimes. Not `localStorage`.
- **"How do you log a user out everywhere?"** Clear the local session, then trigger OIDC logout at the IdP, and use back-channel logout so other apps end their sessions. Access tokens already issued live until they expire, which is why they are short.

### One-minute whiteboard script

1. Draw three boxes: **Browser**, **API**, **Identity provider**.
2. Browser to IdP: "The user signs in here, with MFA, and gets a code."
3. Browser back to IdP: "The code plus PKCE verifier becomes an access token."
4. Browser to API: "The bearer token goes in the Authorization header."
5. API: "It validates signature, issuer, audience and expiry, then checks scope or role."
6. Add a fourth box, **Downstream service**: "It gets its own token via managed identity or On-Behalf-Of, never the user's raw token."
7. Close with: "Short tokens, rotated refresh, secrets in Key Vault, audit everything."
