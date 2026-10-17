<html><head></head><body><div><div></div><div><div><h1><span>Authentication </span><span>&amp; </span><span>Authorization </span><span>— </span><span>Complete </span><span>Architecture </span><span>Deep </span><span>Dive</span></h1><p><span>Based </span><span>on </span><span>your </span><span>wiki, </span><span><span><a href="https://github.com/Jitendra10napit/DesignPattern/wiki/Authentication-Architecture-understading?utm_source=chatgpt.com"><span><span>Authentication </span><span>Architecture </span><span>Understanding</span></span><span></span></a></span></span><span>, </span><span>the </span><span>central </span><span>idea </span><span>is </span><span>that </span><span><span>authentication </span><span>is </span><span>not </span><span>just </span><span>logging </span><span>in, </span><span>and </span><span>authorization </span><span>is </span><span>not </span><span>just </span><span>checking </span><span>a </span><span>role.</span></span> <span>They </span><span>are </span><span>separate </span><span>responsibilities </span><span>that </span><span>work </span><span>together </span><span>across </span><span>identity </span><span>providers, </span><span>token </span><span>services, </span><span>application </span><span>sessions, </span><span>APIs, </span><span>and </span><span>downstream </span><span>services. </span><span><span><span></span></span></span></p><div><div><div><img src="https://www.google.com/s2/favicons?domain=https://github.com&amp;sz=32"></div></div><div><div><span><span>GitHub</span></span></div></div></div><p></p><p><span>I'll </span><span>explain </span><span>this </span><span>from </span><span>a </span><span>.NET </span><span>Technical </span><span>Architect </span><span>perspective, </span><span>using </span><span>your </span><span>wiki's </span><span>actual </span><span>architecture </span><span>and </span><span>connecting </span><span>it </span><span>to </span><span>Angular, </span><span>Duende </span><span>IdentityServer, </span><span>Azure </span><span>AD/Entra </span><span>ID, </span><span>ADFS, </span><span>SAML, </span><span>OIDC, </span><span>OAuth </span><span>2.0, </span><span>JWT, </span><span>BFF, </span><span>and </span><span>downstream </span><span>API </span><span>security.</span></p><h2><span>1. </span><span>Understand </span><span>the </span><span>architecture </span><span>in </span><span>one </span><span>picture</span></h2><p><span>Your </span><span>wiki </span><span>describes </span><span>an </span><span>Investigator </span><span>Portal </span><span>that </span><span>delegates </span><span>identity </span><span>verification </span><span>to </span><span>an </span><span>external </span><span>agency </span><span>Identity </span><span>Provider </span><span>through </span><span>Duende </span><span>IdentityServer. </span><span>After </span><span>successful </span><span>login, </span><span>the </span><span>Portal </span><span>establishes </span><span>its </span><span>own </span><span>application </span><span>session </span><span>using </span><span>a </span><span>secure </span><span>authentication </span><span>cookie. </span><span><span><span></span></span></span></p><div><div><div><img src="https://www.google.com/s2/favicons?domain=https://github.com&amp;sz=32"></div></div><div><div><span><span>GitHub</span></span></div></div></div><p></p><div><div><p><span><span>1. </span><span>User </span><span>+ </span><span>Browser</span></span></p><p><span>Chrome </span><span>/ </span><span>Edge </span><span>/ </span><span>Angular </span><span>UI</span></p></div><div><p><span>HTTPS </span><span>· </span><span>OIDC </span><span>Authorization </span><span>Code </span><span>+ </span><span>PKCE</span></p></div><div><p><span><span>2. </span><span>Duende </span><span>IdentityServer</span></span></p><p><span>OIDC </span><span>authority </span><span>· </span><span>token </span><span>service </span><span>· </span><span>federation </span><span>broker</span></p></div><div><p><span>Federated </span><span>authentication</span></p></div><div><p><span><span>3. </span><span>Agency </span><span>Identity </span><span>Provider</span></span></p><p><span>Microsoft </span><span>Entra </span><span>ID </span><span>/ </span><span>Azure </span><span>AD </span><span>· </span><span>ADFS </span><span>· </span><span>SAML-based </span><span>IdP</span></p></div><div></div><div><p><span>Successful </span><span>authentication </span><span>returns </span><span>through </span><span>the </span><span>login </span><span>flow</span></p></div><div><p><span><span>4. </span><span>Investigator </span><span>Portal </span><span>session</span></span></p><p><span>Secure </span><span>authentication </span><span>cookie </span><span>+ </span><span>server-side </span><span>session/ticket</span></p></div><div><p><span>Authenticated </span><span>application </span><span>requests</span></p></div><div><p><span><span>5. </span><span>Application </span><span>resources</span></span></p><p><span>Portal </span><span>· </span><span>APIs </span><span>· </span><span>data </span><span>· </span><span>resource-level </span><span>authorization</span></p></div></div><p><span>The </span><span>critical </span><span>distinction </span><span>is </span><span>that </span><span>there </span><span>are </span><span>multiple </span><span>security </span><span>boundaries:</span></p><ul><li><div><div><p><span>The </span><span>external </span><span>IdP </span><span>verifies </span><span>the </span><span>user's </span><span>identity.</span></p></div></div></li><li><div><div><p><span>Duende </span><span>establishes </span><span>a </span><span>consistent </span><span>OIDC </span><span>identity/token </span><span>interface </span><span>for </span><span>the </span><span>Portal.</span></p></div></div></li><li><div><div><p><span>The </span><span>Portal </span><span>establishes </span><span>its </span><span>own </span><span>application </span><span>session.</span></p></div></div></li><li><div><div><p><span>Authorization </span><span>determines </span><span>what </span><span>that </span><span>user </span><span>can </span><span>actually </span><span>do.</span></p></div></div></li></ul><p><span>These </span><span>are </span><span>related, </span><span>but </span><span>they </span><span>are </span><span>not </span><span>the </span><span>same </span><span>operation.</span></p><h2><span>2. </span><span>Authentication </span><span>vs. </span><span>authorization</span></h2><div><div><div></div><div><p><span><span>Authentication </span><span>— </span><span>Who </span><span>are </span><span>you?</span></span></p><p><span>Verifies </span><span>the </span><span>identity </span><span>of </span><span>a </span><span>user </span><span>or </span><span>workload. </span><span>For </span><span>example, </span><span>the </span><span>agency </span><span>IdP </span><span>confirms </span><span>that </span><span>the </span><span>user </span><span>successfully </span><span>signed </span><span>in.</span></p><p><span>Typical </span><span>mechanisms: </span><span>OIDC </span><span>login, </span><span>SAML </span><span>assertion, </span><span>certificates, </span><span>service </span><span>credentials.</span></p></div></div><div></div><div><div></div><div><p><span><span>Authorization </span><span>— </span><span>What </span><span>are </span><span>you </span><span>allowed </span><span>to </span><span>do?</span></span></p><p><span>Determines </span><span>whether </span><span>that </span><span>authenticated </span><span>identity </span><span>may </span><span>access </span><span>a </span><span>particular </span><span>operation </span><span>or </span><span>resource.</span></p><p><span>Typical </span><span>mechanisms: </span><span>scopes, </span><span>roles, </span><span>policies, </span><span>ownership </span><span>checks, </span><span>resource </span><span>permissions.</span></p></div></div></div><p><span>Imagine </span><span>an </span><span>investigator </span><span>signs </span><span>in </span><span>successfully.</span></p><ul><li><div><div><p><span>Authentication </span><span>succeeds: </span><span>the </span><span>system </span><span>knows </span><span>the </span><span>investigator's </span><span>identity.</span></p></div></div></li><li><div><div><p><span>Authorization </span><span>may </span><span>allow </span><span>viewing </span><span>a </span><span>CCTV </span><span>case.</span></p></div></div></li><li><div><div><p><span>It </span><span>may </span><span>deny </span><span>deleting </span><span>that </span><span>case.</span></p></div></div></li><li><div><div><p><span>It </span><span>may </span><span>allow </span><span>viewing </span><span>cases </span><span>from </span><span>Agency </span><span>A </span><span>but </span><span>deny </span><span>viewing </span><span>cases </span><span>belonging </span><span>to </span><span>Agency </span><span>B.</span></p></div></div></li></ul><p><span><span>An </span><span>authenticated </span><span>user </span><span>is </span><span>not </span><span>automatically </span><span>an </span><span>authorized </span><span>user.</span></span></p><p><span>A </span><span>useful </span><span>interview </span><span>mnemonic </span><span>is:</span></p><blockquote><p><span><span>OIDC </span><span>= </span><span>identity; </span><span>OAuth </span><span>2.0 </span><span>= </span><span>delegated </span><span>access; </span><span>JWT </span><span>= </span><span>a </span><span>token </span><span>format; </span><span>authorization </span><span>= </span><span>permission </span><span>enforcement.</span></span></p></blockquote><p><span>One </span><span>nuance: </span><span>OAuth </span><span>2.0 </span><span>can </span><span>also </span><span>support </span><span>machine-to-machine </span><span>access, </span><span>where </span><span>there </span><span>is </span><span>no </span><span>human </span><span>login </span><span>involved.</span></p><h2><span>3. </span><span>Understand </span><span>every </span><span>component </span><span>in </span><span>your </span><span>wiki</span></h2><p><span>The </span><span>first </span><span>step </span><span>toward </span><span>architect-level </span><span>understanding </span><span>is </span><span>knowing </span><span>exactly </span><span>which </span><span>component </span><span>owns </span><span>which </span><span>responsibility.</span></p><div>
Component | Responsibility
-- | --
Agency IdP | Authenticates the user and may enforce MFA or conditional access.
Duende IdentityServer | Acts as the Portal's OIDC authority and federation broker.
TenantService | Resolves agency-specific authentication configuration.
IdP hint provider | Selects the appropriate upstream identity provider.
ProfileService / UserService | Supplies and enriches application identity claims.
Investigator Portal | Handles the OIDC callback and establishes the Portal session.
Authentication cookie | Identifies the browser's authenticated Portal session.
Elasticsearch session store | Stores the larger server-side authentication ticket/session payload in the described design.
ASP.NET Core authorization | Enforces access rules for protected application operations.

</div><h3><span>How </span><span>to </span><span>troubleshoot </span><span>systematically</span></h3><p><span>Start </span><span>by </span><span>identifying </span><span>which </span><span>security </span><span>boundary </span><span>failed:</span></p><ul><li><div><div><p><span><span>Before </span><span>the </span><span>IdP:</span></span> <span>tenant </span><span>resolution </span><span>or </span><span>login </span><span>configuration.</span></p></div></div></li><li><div><div><p><span><span>At </span><span>the </span><span>IdP:</span></span> <span>credentials, </span><span>MFA, </span><span>conditional </span><span>access </span><span>or </span><span>federation.</span></p></div></div></li><li><div><div><p><span><span>At </span><span>the </span><span>OIDC </span><span>callback:</span></span> <span>state </span><span>validation, </span><span>authorization </span><span>code </span><span>exchange, </span><span>PKCE </span><span>or </span><span>token </span><span>validation.</span></p></div></div></li><li><div><div><p><span><span>At </span><span>Portal </span><span>session </span><span>creation:</span></span> <span>claims </span><span>mapping, </span><span>cookie </span><span>configuration </span><span>or </span><span>Data </span><span>Protection.</span></p></div></div></li><li><div><div><p><span><span>After </span><span>login:</span></span> <span>session-store </span><span>access, </span><span>session </span><span>expiration </span><span>or </span><span>application </span><span>authorization.</span></p></div></div></li><li><div><div><p><span><span>At </span><span>a </span><span>downstream </span><span>API:</span></span> <span>wrong </span><span>audience, </span><span>expired </span><span>token, </span><span>missing </span><span>scopes/roles </span><span>or </span><span>resource-level </span><span>authorization.</span></p></div></div></li></ul><p><span>This </span><span>approach </span><span>is </span><span>much </span><span>faster </span><span>than </span><span>treating </span><span>every </span><span>authentication </span><span>failure </span><span>as </span><span>an </span><span>Entra </span><span>ID </span><span>problem.</span></p><div></div><h2><span>13. </span><span>What </span><span>I </span><span>would </span><span>focus </span><span>on </span><span>as </span><span>a </span><span>.NET </span><span>Technical </span><span>Architect</span></h2><p><span>You </span><span>can </span><span>understand </span><span>the </span><span>entire </span><span>architecture </span><span>through </span><span>five </span><span>design </span><span>decisions.</span></p><div><div><div></div><div><p><span><span>Decision </span><span>1 </span><span>— </span><span>Who </span><span>owns </span><span>authentication?</span></span></p><p><span>Identify </span><span>the </span><span>authoritative </span><span>IdP, </span><span>federation </span><span>broker, </span><span>OIDC </span><span>client </span><span>and </span><span>application </span><span>session </span><span>owner. </span><span>Avoid </span><span>having </span><span>multiple </span><span>components </span><span>independently </span><span>establish </span><span>conflicting </span><span>identities.</span></p></div></div><div><div></div><div><p><span><span>Decision </span><span>2 </span><span>— </span><span>How </span><span>is </span><span>trust </span><span>represented?</span></span></p><p><span>Understand </span><span>authorization </span><span>codes, </span><span>ID </span><span>tokens, </span><span>access </span><span>tokens, </span><span>cookies, </span><span>issuer </span><span>validation, </span><span>audience </span><span>validation, </span><span>signature </span><span>validation </span><span>and </span><span>token </span><span>lifetime.</span></p></div></div><div><div></div><div><p><span><span>Decision </span><span>3 </span><span>— </span><span>Where </span><span>is </span><span>authorization </span><span>enforced?</span></span></p><p><span>Separate </span><span>API </span><span>scopes </span><span>and </span><span>roles </span><span>from </span><span>business-level </span><span>permissions, </span><span>resource </span><span>ownership </span><span>and </span><span>tenant </span><span>isolation. </span><span>Never </span><span>rely </span><span>exclusively </span><span>on </span><span>frontend </span><span>controls.</span></p></div></div><div><div></div><div><p><span><span>Decision </span><span>4 </span><span>— </span><span>How </span><span>does </span><span>the </span><span>application </span><span>scale?</span></span></p><p><span>Design </span><span>shared </span><span>session </span><span>storage, </span><span>shared </span><span>Data </span><span>Protection </span><span>keys, </span><span>token </span><span>caching, </span><span>high </span><span>availability, </span><span>dependency </span><span>timeouts </span><span>and </span><span>secure </span><span>multi-instance </span><span>deployment.</span></p></div></div><div><div></div><div><p><span><span>Decision </span><span>5 </span><span>— </span><span>How </span><span>does </span><span>the </span><span>system </span><span>recover?</span></span></p><p><span>Define </span><span>behavior </span><span>for </span><span>IdP </span><span>outages, </span><span>expired </span><span>tokens, </span><span>expired </span><span>sessions, </span><span>failed </span><span>token </span><span>exchanges, </span><span>revoked </span><span>sessions </span><span>and </span><span>downstream </span><span>API </span><span>errors.</span></p></div></div></div><h2><span>14. </span><span>Final </span><span>interview-ready </span><span>summary</span></h2><p><span>Here </span><span>is </span><span>the </span><span>explanation </span><span>I </span><span>would </span><span>recommend </span><span>remembering </span><span>and </span><span>practicing </span><span>aloud.</span></p><div><p><span><span>“Our </span><span>application </span><span>uses </span><span>a </span><span>federated </span><span>authentication </span><span>architecture. </span><span>The </span><span>agency's </span><span>identity </span><span>provider </span><span>authenticates </span><span>the </span><span>user, </span><span>while </span><span>Duende </span><span>IdentityServer </span><span>acts </span><span>as </span><span>the </span><span>OIDC </span><span>authority </span><span>and </span><span>federation </span><span>broker. </span><span>The </span><span>Portal </span><span>redirects </span><span>the </span><span>user </span><span>through </span><span>an </span><span>Authorization </span><span>Code </span><span>flow </span><span>with </span><span>PKCE, </span><span>receives </span><span>the </span><span>authorization </span><span>code, </span><span>and </span><span>exchanges </span><span>it </span><span>server-side </span><span>for </span><span>tokens. </span><span>After </span><span>validating </span><span>the </span><span>authentication </span><span>result </span><span>and </span><span>mapping </span><span>the </span><span>required </span><span>claims, </span><span>the </span><span>Portal </span><span>creates </span><span>its </span><span>own </span><span>authentication </span><span>session </span><span>using </span><span>a </span><span>protected </span><span>cookie </span><span>and </span><span>a </span><span>server-side </span><span>session </span><span>store.</span></span></p><p><span><span>On </span><span>subsequent </span><span>requests, </span><span>the </span><span>cookie </span><span>establishes </span><span>the </span><span>Portal </span><span>session. </span><span>Authentication </span><span>middleware </span><span>reconstructs </span><span>the </span><span>user </span><span>principal, </span><span>and </span><span>authorization </span><span>policies </span><span>determine </span><span>whether </span><span>the </span><span>user </span><span>can </span><span>perform </span><span>the </span><span>requested </span><span>operation. </span><span>For </span><span>downstream </span><span>APIs, </span><span>the </span><span>application </span><span>must </span><span>obtain </span><span>a </span><span>suitable </span><span>API </span><span>access </span><span>token </span><span>rather </span><span>than </span><span>forward </span><span>the </span><span>Portal </span><span>cookie. </span><span>We </span><span>separately </span><span>enforce </span><span>scopes, </span><span>roles, </span><span>resource-level </span><span>permissions </span><span>and </span><span>tenant </span><span>isolation. </span><span>For </span><span>production </span><span>scalability, </span><span>we </span><span>use </span><span>shared </span><span>session </span><span>infrastructure </span><span>and </span><span>Data </span><span>Protection </span><span>keys, </span><span>and </span><span>explicitly </span><span>handle </span><span>token </span><span>expiry, </span><span>session </span><span>expiry, </span><span>logout </span><span>and </span><span>identity-provider </span><span>failures.”</span></span></p></div><p><span>The </span><span>most </span><span>important </span><span>mental </span><span>model </span><span>is:</span></p><ul><li><div><div><p><span><span>Identity </span><span>Provider:</span></span> <span>proves </span><span>who </span><span>the </span><span>user </span><span>is.</span></p></div></div></li><li><div><div><p><span><span>IdentityServer:</span></span> <span>brokers </span><span>federation </span><span>and </span><span>issues </span><span>the </span><span>Portal's </span><span>OIDC </span><span>tokens.</span></p></div></div></li><li><div><div><p><span><span>Portal </span><span>cookie:</span></span> <span>establishes </span><span>the </span><span>application's </span><span>session.</span></p></div></div></li><li><div><div><p><span><span>Access </span><span>token:</span></span> <span>grants </span><span>access </span><span>in </span><span>the </span><span>context </span><span>of </span><span>its </span><span>intended </span><span>API.</span></p></div></div></li><li><div><div><p><span><span>Authorization </span><span>policy:</span></span> <span>decides </span><span>whether </span><span>an </span><span>authenticated </span><span>identity </span><span>may </span><span>perform </span><span>an </span><span>action.</span></p></div></div></li><li><div><div><p><span><span>Tenant/resource </span><span>checks:</span></span> <span>determine </span><span>which </span><span>specific </span><span>data </span><span>that </span><span>identity </span><span>may </span><span>access.</span></p></div></div></li></ul><p><span>Once </span><span>you </span><span>can </span><span>explain </span><span>those </span><span>boundaries, </span><span>you </span><span>can </span><span>reason </span><span>about </span><span>most </span><span>enterprise </span><span>authentication </span><span>architectures, </span><span>even </span><span>when </span><span>the </span><span>technologies </span><span>change </span><span>from </span><span>Duende </span><span>to </span><span>Entra </span><span>ID, </span><span>from </span><span>cookies </span><span>to </span><span>bearer </span><span>tokens, </span><span>or </span><span>from </span><span>a </span><span>monolithic </span><span>Portal </span><span>to </span><span>a </span><span>BFF </span><span>and </span><span>microservices.</span></p></div></div></div></body></html># Authentication & Authorization — Complete Architecture Deep Dive

Based on your wiki, [[Authentication Architecture Understanding](https://github.com/Jitendra10napit/DesignPattern/wiki/Authentication-Architecture-understading?utm_source=chatgpt.com)](https://github.com/Jitendra10napit/DesignPattern/wiki/Authentication-Architecture-understading?utm_source=chatgpt.com), the central idea is that authentication is not just logging in, and authorization is not just checking a role. They are separate responsibilities that work together across identity providers, token services, application sessions, APIs, and downstream services.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



I'll explain this from a .NET Technical Architect perspective, using your wiki's actual architecture and connecting it to Angular, Duende IdentityServer, Azure AD/Entra ID, ADFS, SAML, OIDC, OAuth 2.0, JWT, BFF, and downstream API security.

## 1. Understand the architecture in one picture

Your wiki describes an Investigator Portal that delegates identity verification to an external agency Identity Provider through Duende IdentityServer. After successful login, the Portal establishes its own application session using a secure authentication cookie.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



1\. User + Browser

Chrome / Edge / Angular UI

HTTPS · OIDC Authorization Code + PKCE

2\. Duende IdentityServer

OIDC authority · token service · federation broker

Federated authentication

3\. Agency Identity Provider

Microsoft Entra ID / Azure AD · ADFS · SAML-based IdP

Successful authentication returns through the login flow

4\. Investigator Portal session

Secure authentication cookie + server-side session/ticket

Authenticated application requests

5\. Application resources

Portal · APIs · data · resource-level authorization

The critical distinction is that there are multiple security boundaries:

- The external IdP verifies the user's identity.
- Duende establishes a consistent OIDC identity/token interface for the Portal.
- The Portal establishes its own application session.
- Authorization determines what that user can actually do.

These are related, but they are not the same operation.

## 2. Authentication vs. authorization

Authentication — Who are you?

Verifies the identity of a user or workload. For example, the agency IdP confirms that the user successfully signed in.

Typical mechanisms: OIDC login, SAML assertion, certificates, service credentials.

Authorization — What are you allowed to do?

Determines whether that authenticated identity may access a particular operation or resource.

Typical mechanisms: scopes, roles, policies, ownership checks, resource permissions.

Imagine an investigator signs in successfully.

- Authentication succeeds: the system knows the investigator's identity.
- Authorization may allow viewing a CCTV case.
- It may deny deleting that case.
- It may allow viewing cases from Agency A but deny viewing cases belonging to Agency B.

An authenticated user is not automatically an authorized user.

A useful interview mnemonic is:

> OIDC = identity; OAuth 2.0 = delegated access; JWT = a token format; authorization = permission enforcement.

One nuance: OAuth 2.0 can also support machine-to-machine access, where there is no human login involved.

## 3. Understand every component in your wiki

The first step toward architect-level understanding is knowing exactly which component owns which responsibility.

| Component                    | Responsibility                                                                               |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| Agency IdP                   | Authenticates the user and may enforce MFA or conditional access.                            |
| Duende IdentityServer        | Acts as the Portal's OIDC authority and federation broker.                                   |
| TenantService                | Resolves agency-specific authentication configuration.                                       |
| IdP hint provider            | Selects the appropriate upstream identity provider.                                          |
| ProfileService / UserService | Supplies and enriches application identity claims.                                           |
| Investigator Portal          | Handles the OIDC callback and establishes the Portal session.                                |
| Authentication cookie        | Identifies the browser's authenticated Portal session.                                       |
| Elasticsearch session store  | Stores the larger server-side authentication ticket/session payload in the described design. |
| ASP.NET Core authorization   | Enforces access rules for protected application operations.                                  |

Your wiki describes tenant resolution and IdP selection as separate decisions, and claims normalization as a responsibility of the IdentityServer boundary.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub

+1



### Why use Duende IdentityServer instead of connecting the Portal directly to every IdP?

Imagine three agencies:

- Agency A uses Microsoft Entra ID.
- Agency B uses ADFS.
- Agency C uses a SAML-based identity provider.

Without a federation layer, the Portal may need separate integration logic for each provider.

With Duende, the Portal can use one consistent OIDC integration while Duende handles the upstream federation differences.

Without federation abstraction

Investigator Portal

Entra integration

ADFS integration

SAML integration

With federation abstraction

Investigator Portal — OIDC client

Duende IdentityServer

Entra ID

ADFS

SAML IdP

Architectural benefit: reduced coupling, a consistent authentication contract, and one place to handle federation-specific behavior.

The trade-off is an additional critical service. If IdentityServer becomes unavailable, new logins and token exchanges may fail even if the Portal itself is healthy.

## 4. Deep understanding of the login flow

Let's follow one investigator from opening the application to accessing a protected page.

The following is the OIDC Authorization Code flow described in your wiki, with the responsibilities separated at each step.

## 1

Browser requests the Portal

`GET /investigator`

The Portal checks whether the request contains a valid application session cookie. If not, it starts an OIDC challenge.

## 2

Portal redirects to Duende

The authorization request contains values such as `client_id`, `redirect_uri`, `response_type=code`, `scope`, `state`, `nonce` and, where configured, PKCE parameters.

The Portal does not send the user's password to Duende.

## 3

Duende selects the agency IdP

Tenant configuration and the IdP hinting logic determine the appropriate upstream provider. The user may then sign in with Entra ID, ADFS or the relevant federated provider.

## 4

Agency IdP authenticates the user

The IdP verifies the user's credentials and may perform MFA or other checks. It returns a trusted authentication result through the configured federation protocol.

## 5

Duende issues an authorization code to the Portal flow

The browser is redirected to the Portal's callback with a short-lived code. The code is not the access token.

## 6

Portal exchanges the code for tokens

The Portal backend redeems the code at Duende's token endpoint, using the configured client authentication and PKCE verifier when applicable. Duende returns tokens according to the client's requested flow and scopes.

## 7

Portal validates the result and builds its identity

The OIDC handler validates the protocol response and tokens as appropriate. The Portal maps claims, applies application-specific identity enrichment, and establishes its authentication ticket.

## 8

Portal creates its session

ASP.NET Core issues the configured authentication cookie. On later requests, the browser sends that cookie, and the Portal restores the session and evaluates authorization.

This sequence, including the backend code exchange and the transition to a Portal cookie session, is explicitly covered by your wiki.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub

+2



### What does PKCE protect against?

PKCE stands for Proof Key for Code Exchange.

At the start of login, the client generates a secret random `code_verifier` and derives a `code_challenge`. When redeeming the authorization code, it proves possession of the verifier.

If an attacker steals the authorization code but does not possess the verifier, the attacker cannot normally redeem that code through the PKCE-protected flow.

PKCE complements the authorization code flow; it does not replace HTTPS, redirect URI validation, client authentication where required, or proper token validation.

### What do `state` and `nonce` do?

- `state` correlates the authorization request with the callback and helps defend against login CSRF. It must be validated against the initiating transaction.
- `nonce` binds the ID token to the authentication request and helps detect ID-token replay/substitution attacks.

These values are not interchangeable, and neither is a user permission.

## 5. OIDC vs. OAuth 2.0 vs. SAML vs. JWT

These concepts often get mixed up in interviews because they operate at different levels.

| Concept               | What it is                                  | Purpose                                                                                           |
| --------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| OAuth 2.0             | Authorization framework                     | Grants access to protected resources.                                                             |
| OpenID Connect (OIDC) | Identity layer on OAuth 2.0                 | Communicates authentication results and user identity.                                            |
| SAML 2.0              | XML-based federation and assertion standard | Communicates authentication and related attributes between identity systems.                      |
| JWT                   | Token format                                | Represents claims in a compact, structured format.                                                |
| Duende IdentityServer | Identity and authorization server product   | Issues tokens and brokers identity federation in your architecture.                               |
| MSAL                  | Microsoft authentication library            | Implements client-side authentication and token acquisition against Microsoft identity platforms. |

Your wiki's important architectural choice is that upstream providers may use different technologies, while the Portal consumes a consistent OIDC interface.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



For example, a SAML-based agency IdP can authenticate a user through a federation arrangement, while the Portal's own OIDC client receives an authorization code from Duende.

Important: SAML is not a type of JWT. A SAML assertion is typically XML; a JWT is a different token format.

## 6. ID Token vs. Access Token vs. Authentication Cookie

This is one of the most important topics in the entire architecture.

ID Token

It tells the OIDC client about the authentication event and the authenticated subject.

Audience: the OIDC client. It is not a substitute for an API access token.

Access Token

It is issued for a resource/API and carries the authorization information that resource can use.

Audience: the intended API/resource. The API must validate it and enforce the relevant permissions.

Application Authentication Cookie

It establishes the Portal's own browser session after login.

Audience in practice: the Portal's cookie-authentication middleware, not a downstream bearer-token API.

Your wiki says the Portal can retain identity and token information in its authentication ticket while keeping the full ticket server-side.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub

+1



The distinction to remember is:

- The ID token proves identity to the OIDC client.
- The access token is presented to the API for which it was issued.
- The cookie proves possession of an established Portal session.

A Portal cookie should not be sent to a downstream API as if it were a JWT bearer access token.

Likewise, an access token issued for API A should not automatically be accepted by API B. The token's intended audience and the API's validation rules must match.

## 7. The most important part of your wiki: cookie + server-side session

Your wiki describes a split-session architecture in which the browser holds a protected cookie, while the complete authentication ticket and session data are stored server-side in Elasticsearch.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



Think of it like a cloakroom ticket.

- The browser holds a ticket identifying its session.
- The Portal uses that ticket to recover the corresponding server-side session.
- The server-side session contains the larger authentication state, such as claims, token information, and session metadata.

Browser

Protected authentication cookie

Cookie sent with eligible Portal requests

Portal / ASP.NET Core

Validates cookie and restores authenticated principal

Session lookup

Elasticsearch session store

Full authentication ticket and session payload

### Why not store everything in the browser cookie?

A large cookie increases HTTP request size and can exceed browser, proxy, or server limits. Server-side storage keeps the browser credential relatively small and can make centralized session revocation easier.

But there is a trade-off: the session store becomes a critical runtime dependency. If it is unavailable, otherwise-valid sessions may fail to load.

Also, a server-side ticket store is not automatically secure just because it is server-side. Access control, encryption where appropriate, expiration, monitoring, and data-protection practices still matter.

### What do `HttpOnly`, `Secure`, and `SameSite` mean?

| Setting        | Purpose                                                                                                                 |
| -------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `HttpOnly`     | Prevents browser JavaScript from directly reading the cookie.                                                           |
| `Secure`       | Sends the cookie only over HTTPS.                                                                                       |
| `SameSite=Lax` | Restricts many cross-site cookie transmissions while allowing common top-level navigation patterns used by login flows. |

These settings reduce exposure, but they do not eliminate every attack.

For example, `HttpOnly` does not prevent malicious JavaScript from making authenticated requests during an XSS attack. Cookie-based authentication also needs appropriate CSRF protection, especially for state-changing requests.

### What is ASP.NET Core Data Protection?

ASP.NET Core Data Protection protects the authentication cookie and other protected application data.

Your wiki identifies a particularly important production issue: all Portal instances must be able to use compatible, shared Data Protection key material.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



Suppose you deploy three instances behind a load balancer:

- Portal A issues a cookie.
- The next request reaches Portal B.
- Portal B cannot decrypt the cookie because the instances use different key rings.
- The Portal treats the request as unauthenticated and may redirect the user to login again.

The user experiences random logouts, although the root cause is the infrastructure configuration.

Architectural lesson: use a durable, shared, securely protected Data Protection key ring, and configure the same application discriminator and compatible cookie settings across instances. A shared session store alone does not solve cookie decryption problems.

## 8. Tenant resolution and identity-provider selection

Your wiki describes two separate questions that must be answered before the correct login flow can begin.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



Decision 1 — Which agency/tenant?

Example: Agency A or Agency B.

The TenantService resolves the tenant's configuration, such as its authority and client identifier.

Decision 2 — Which IdP within that tenant?

The IdP hint provider selects the upstream identity provider based on the configured priority rules.

Start the correct authentication challenge

Redirect the user through the selected provider and return to the correct OIDC callback.

The wiki describes an IdP hint priority chain involving a JWT claim, a query-string hint, and the hostname. The precise precedence is an implementation-specific detail; the important principle is that the application must resolve the correct tenant and provider consistently.

### Why is this security-sensitive?

Imagine a user visits `agency-a.portal.com` but supplies a hint identifying Agency B.

If the application trusts the hint blindly, it could initiate authentication using the wrong configuration or confuse tenant context.

An architect should ensure that:

- Tenant and IdP identifiers are validated against trusted configuration.
- A client cannot arbitrarily select another tenant's credentials or authority.
- Tenant context is preserved and validated throughout the callback.
- OIDC `state`, redirect URIs, and any tenant-specific protected state are validated.
- Authentication does not itself grant access to another tenant's data.

A successful login through the correct IdP still does not prove that the user is authorized for a particular agency's cases.

## 9. Now understand authorization deeply

Your wiki's main focus is the authentication and session architecture. The following is the authorization layer you should understand alongside it.

Authorization starts after the application has established a trustworthy identity. The system must evaluate whether the identity is permitted to perform the requested action on the requested resource.

### The four main authorization models

1\. RBAC — Role-Based Access Control

Permissions are assigned to roles, and users receive roles.

Example: `Investigator`, `Supervisor`, `Administrator`.

Use when permissions naturally map to job functions. Watch out for role explosion when access rules become very specific.

2\. ABAC — Attribute-Based Access Control

Decisions use attributes of the user, resource, action, or environment.

Example: permit access when the investigator's agency matches the case's agency and the case is not restricted.

Use when rules depend on context, ownership, classification, location, or time.

3\. ACL — Access Control List

Each resource has an explicit list of users or groups with access.

Example: Case 1001 is shared with Investigator A and Supervisor B.

Use when access must be granted individually or per resource.

4\. Relationship-Based Access Control (ReBAC)

Access depends on relationships between a subject and a resource.

Example: an investigator can view a case because they are assigned to the case's team.

Use when sharing, team membership, ownership, and resource relationships dominate the access rules.

In enterprise applications, these models can be combined. For example, RBAC can decide whether a user may view cases at all, while ABAC or ReBAC decides which individual cases they may view.

### Authentication claims vs. permissions

Consider this illustrative set of claims:

```
{
  "sub": "user-123",
  "tenant_id": "agency-a",
  "role": "Investigator",
  "scope": "cases.read"
}
```

These claims are not all interchangeable.

- `sub` identifies the subject.
- `tenant_id` identifies the tenant context if issued and trusted under the system's contract.
- `role` may contribute to an authorization decision.
- `scope` expresses a granted API permission in the token's authorization context.

The API must not blindly trust a JSON object sent by the browser. It must validate the actual token or establish a trusted server-side identity before relying on claims.

Also, a role claim in an access token is not necessarily the same as an application's own business authorization. The application may need to check its database for case assignment, tenant membership, or resource restrictions.

### How authorization is enforced in ASP.NET Core

Here is a simple .NET example of endpoint authorization:

```
[ApiController]
[Route("api/cases")]
[Authorize]
public class CasesController : ControllerBase
{
    [HttpGet]
    [Authorize(Policy = "CasesRead")]
    public IActionResult GetCases()
    {
        return Ok("Cases returned");
    }

    [HttpDelete("{id:int}")]
    [Authorize(Roles = "Supervisor,Administrator")]
    public IActionResult DeleteCase(int id)
    {
        return NoContent();
    }
}
```

The controller demonstrates two distinct checks:

- `CasesRead` is a policy that must be configured in the application.
- `Roles` restricts the delete endpoint to the named roles.

For a bearer-token API, ASP.NET Core authentication middleware must first validate the incoming token. The authorization middleware then evaluates endpoint policies.

For a cookie-authenticated Portal, the cookie authentication handler reconstructs the principal, and authorization evaluates that principal.

Neither a hidden Angular button nor an Angular route guard is a security boundary. The server must enforce the permission even if a user calls the endpoint directly.

### Resource-level authorization

Suppose an investigator has permission to read cases, but only within their agency.

A basic role check is insufficient. You need a resource-level check:

```
var caseRecord = await dbContext.Cases
    .SingleOrDefaultAsync(c => c.Id == id);

if (caseRecord is null)
    return NotFound();

var userTenantId = User.FindFirst("tenant_id")?.Value;

if (caseRecord.TenantId != userTenantId)
    return Forbid();

return Ok(caseRecord);
```

This is an illustrative starting point, not a complete production authorization implementation. The application must establish `tenant_id` from a trusted identity source, enforce any required read permission first, and handle administrators or cross-tenant access only through explicitly defined policies.

A more maintainable design would move this decision into a resource-based authorization handler and consider tenant filtering directly in the data-access layer.

### The architect's authorization checklist

For each protected operation, ask:

1. Who is making the request?
2. Is the identity trustworthy?
3. Is the identity authenticated through the expected scheme?
4. Does the caller have the required API permission?
5. Is the caller allowed to access this specific resource?
6. Does the resource belong to the correct tenant?
7. Are the rules enforced on the server?
8. Are failures logged without exposing sensitive data?

This separates authentication, API authorization, business authorization, and tenant isolation instead of treating them as a single check.

## 10. How this architecture differs from Angular + MSAL + .NET API + BFF

This is an important distinction for your .NET/Azure architecture interviews.

Your wiki describes a Portal that uses OIDC with Duende and then establishes a cookie session. A modern Angular application can use a similar backend-for-frontend (BFF) pattern, but the implementation details depend on which component owns the OIDC client and session.

There are two common architectures.

### Option A — Angular SPA + MSAL

Angular + MSAL

Authorization Code + PKCE

Sign-in and token acquisition

Entra ID

Access token in Authorization header

.NET Web API

Validates token and enforces authorization

MSAL manages token acquisition and its configured cache. The browser-based SPA is a public client and cannot safely hold a client secret.

### Option B — Angular + BFF

Angular

Uses a session cookie for BFF requests

Cookie-authenticated requests

.NET BFF

OIDC login · session · server-side tokens

API-specific access token

Downstream API

Validates its token and enforces authorization

The BFF keeps OAuth tokens server-side and sends the appropriate token to the downstream API. Cookie-based requests require appropriate CSRF protection.

### What changes when you introduce a BFF?

In a BFF architecture, the browser does not need to handle downstream API access tokens directly. The BFF establishes the application session and manages the server-side token acquisition process.

A typical request looks like this:

1. Angular sends a request to the BFF with its session cookie.
2. The BFF validates the session.
3. The BFF obtains or retrieves a suitable access token for the target API.
4. The BFF sends the token to that API in the `Authorization: Bearer` header.
5. The API validates the token and checks permissions.
6. The API returns its response to the BFF, which returns the appropriate response to Angular.

This is similar to the cookie/session part of your wiki, but it does not mean that the wiki's Portal necessarily implements this exact downstream API flow.

### Managed identity vs. delegated access

Suppose the BFF calls an Orders API.

- Managed identity / client credentials: The BFF accesses the API as an application or workload. The API sees the application identity, not necessarily the user's delegated identity.
- On-Behalf-Of (OBO): The BFF obtains a downstream token representing delegated user access, when the identity platform, token configuration, permissions, and consent support that flow.

These are not interchangeable. Choose based on whether the downstream operation must enforce the individual user's identity and delegated permissions or can operate under a service identity.

Also, do not forward the same token indiscriminately to every downstream service. Each service must receive a token issued for its intended audience.

## 11. Token expiration, session expiration and logout

Your wiki explicitly separates the Portal session lifetime from the OIDC token lifetime.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



Imagine this situation:

- The user signed in at 9:00 AM.
- An access token expires at 10:00 AM.
- The Portal's application session is valid until 11:00 AM.

At 10:05 AM, the user may still have a valid Portal session, but an API request could fail if the Portal cannot acquire a usable access token.

The correct response depends on the architecture: the application may silently acquire or refresh a token when supported, or require reauthentication. A valid Portal cookie does not extend an expired access token.

There are at least three different lifetimes to manage:

| Lifetime                  | What it controls                                              |
| ------------------------- | ------------------------------------------------------------- |
| Access token              | How long a particular API token remains valid.                |
| Portal session            | How long the user can continue using the application session. |
| Identity-provider session | How long the upstream IdP maintains its own login session.    |

These lifetimes are related, but they are not automatically identical.

### What happens during logout?

A complete logout design considers several separate actions:

1. Invalidate the Portal's local session.
2. Expire or remove the browser's authentication cookie.
3. Remove or invalidate server-side session data as appropriate.
4. If required, initiate the OIDC end-session flow with Duende.
5. Decide whether the upstream IdP session should also be terminated.
6. Handle any remaining tokens according to their revocation and expiration behavior.

Clearing the Portal cookie does not necessarily sign the user out of Entra ID or another upstream IdP. Likewise, ending the IdP session does not automatically invalidate every access token already issued.

This distinction is essential when diagnosing unexpected automatic sign-ins after logout.

## 12. Failure scenarios an architect must be able to explain

Your wiki contains a useful set of operational failure cases, including tenant configuration failures, IdP outages, PKCE mismatches, unavailable session storage, and Data Protection key mismatches.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



| Failure                                      | Likely symptom                                 | Investigation                                                                |
| -------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------- |
| Wrong authority or client ID                 | OIDC error or failed login                     | Validate tenant configuration, issuer, client registration and callback URI. |
| Upstream IdP unavailable                     | New logins fail                                | Check federation availability and connectivity.                              |
| Invalid or expired authorization code        | Callback fails                                 | Check code lifetime, reuse, redirect URI and token exchange.                 |
| PKCE mismatch                                | Code redemption rejected                       | Check the initiating transaction and verifier handling.                      |
| ProfileService unavailable                   | Missing claims or failed login                 | Check profile/claims dependencies and timeouts.                              |
| Session store unavailable                    | Existing sessions cannot be restored           | Check Elasticsearch connectivity and session lookup failures.                |
| Data Protection keys differ across instances | Intermittent login redirects                   | Check shared key ring, application configuration and deployment consistency. |
| Access token expired                         | Downstream API returns an authentication error | Check token acquisition, renewal and API response handling.                  |
| Portal session expired                       | User is challenged again                       | Check session lifetime, idle timeout and cookie behavior.                    |
| Tenant context mismatch                      | Wrong agency configuration or denied access    | Trace tenant resolution and enforce tenant isolation.                        |

### How to troubleshoot systematically

Start by identifying which security boundary failed:

- Before the IdP: tenant resolution or login configuration.
- At the IdP: credentials, MFA, conditional access or federation.
- At the OIDC callback: state validation, authorization code exchange, PKCE or token validation.
- At Portal session creation: claims mapping, cookie configuration or Data Protection.
- After login: session-store access, session expiration or application authorization.
- At a downstream API: wrong audience, expired token, missing scopes/roles or resource-level authorization.

This approach is much faster than treating every authentication failure as an Entra ID problem.

## 13. What I would focus on as a .NET Technical Architect

You can understand the entire architecture through five design decisions.

Decision 1 — Who owns authentication?

Identify the authoritative IdP, federation broker, OIDC client and application session owner. Avoid having multiple components independently establish conflicting identities.

Decision 2 — How is trust represented?

Understand authorization codes, ID tokens, access tokens, cookies, issuer validation, audience validation, signature validation and token lifetime.

Decision 3 — Where is authorization enforced?

Separate API scopes and roles from business-level permissions, resource ownership and tenant isolation. Never rely exclusively on frontend controls.

Decision 4 — How does the application scale?

Design shared session storage, shared Data Protection keys, token caching, high availability, dependency timeouts and secure multi-instance deployment.

Decision 5 — How does the system recover?

Define behavior for IdP outages, expired tokens, expired sessions, failed token exchanges, revoked sessions and downstream API errors.

## 14. Final interview-ready summary

Here is the explanation I would recommend remembering and practicing aloud.

“Our application uses a federated authentication architecture. The agency's identity provider authenticates the user, while Duende IdentityServer acts as the OIDC authority and federation broker. The Portal redirects the user through an Authorization Code flow with PKCE, receives the authorization code, and exchanges it server-side for tokens. After validating the authentication result and mapping the required claims, the Portal creates its own authentication session using a protected cookie and a server-side session store.

On subsequent requests, the cookie establishes the Portal session. Authentication middleware reconstructs the user principal, and authorization policies determine whether the user can perform the requested operation. For downstream APIs, the application must obtain a suitable API access token rather than forward the Portal cookie. We separately enforce scopes, roles, resource-level permissions and tenant isolation. For production scalability, we use shared session infrastructure and Data Protection keys, and explicitly handle token expiry, session expiry, logout and identity-provider failures.”

The most important mental model is:

- Identity Provider: proves who the user is.
- IdentityServer: brokers federation and issues the Portal's OIDC tokens.
- Portal cookie: establishes the application's session.
- Access token: grants access in the context of its intended API.
- Authorization policy: decides whether an authenticated identity may perform an action.
- Tenant/resource checks: determine which specific data that identity may access.

Once you can explain those boundaries, you can reason about most enterprise authentication architectures, even when the technologies change from Duende to Entra ID, from cookies to bearer tokens, or from a monolithic Portal to a BFF and microservices.