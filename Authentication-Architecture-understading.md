
<img width="1033" height="1261" alt="image" src="https://github.com/user-attachments/assets/77b61d28-fc95-4031-9175-ada3e9ae5b01" />


<html>
<body>
<!--StartFragment--><blockquote data-start="225" data-end="382"><p data-start="227" data-end="382" class="PDq2pG_selectionAnchorContainer"><strong data-start="227" data-end="382">gency IdP proves who the user is → Duende IdentityServer brokers that identity → Portal establishes its own application session using a secure cookie.</strong><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></p>
</blockquote>
<p data-start="384" data-end="492">Your document supports this overall model and the detailed flow below. <span class="contents" data-content-reference-start="455" data-content-reference-end="486"></span></p>
<h1 data-section-id="omns0q" data-start="494" data-end="530">1. The architecture in one picture</h1>
<pre class="overflow-visible! px-0!" data-start="532" data-end="2155"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                         AUTHENTICATION TRUST
 ──────────────────────────────────────────────────────────────────────

 ┌──────────────┐        OIDC         ┌──────────────────┐
 │              │ ──────────────────▶ │                  │
 │    Browser   │                      │  Token Service   │
 │ Chrome/Edge  │ ◀────────────────── │ Duende           │
 │              │                      │ IdentityServer   │
 └──────┬───────┘                      └────────┬─────────┘
        │                                       │
        │ HTTPS                                │ Federation
        │                                       │
        ▼                                       ▼
 ┌──────────────┐                       ┌──────────────────┐
 │    Portal    │                       │   Agency IdP     │
 │ Investigator │                       │                  │
 │    Portal    │                       │ Azure AD / ADFS  │
 └──────────────┘                       │ / SAML           │
                                        └──────────────────┘


        AFTER AUTHENTICATION

 Browser
    │
    │ Authentication Cookie
    ▼
 Portal
    │
    │ Session lookup
    ▼
 Elasticsearch
 ┌───────────────────────────────────────────┐
 │ Authentication Ticket                     │
 │                                           │
 │ • User claims                             │
 │ • ID Token                                │
 │ • Access Token                            │
 │ • Session information                     │
 │ • Activity/lifetime information           │
 └───────────────────────────────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2157" data-end="2229">There are actually <strong data-start="2176" data-end="2219">two different authentication mechanisms</strong> involved:</p>
<h3 data-section-id="m5gosc" data-start="2231" data-end="2247">Before login</h3>
<p data-start="2249" data-end="2285"><strong data-start="2249" data-end="2285">OIDC / Authorization Code + PKCE</strong></p>
<p data-start="2287" data-end="2304">This establishes:</p>
<blockquote data-start="2306" data-end="2376">
<p data-start="2308" data-end="2376">“This person has been authenticated by a trusted identity provider.”</p>
</blockquote>
<h3 data-section-id="18lxmxt" data-start="2378" data-end="2393">After login</h3>
<p data-start="2395" data-end="2454"><strong data-start="2395" data-end="2454">Application authentication cookie + server-side session</strong></p>
<p data-start="2456" data-end="2473">This establishes:</p>
<blockquote data-start="2475" data-end="2537">
<p data-start="2477" data-end="2537">“This browser has an authenticated session with our Portal.”</p>
</blockquote>
<p data-start="2539" data-end="2601">That distinction is the key to understanding the architecture.</p>
<hr data-start="2603" data-end="2606">
<h1 data-section-id="1cpbj8v" data-start="2608" data-end="2657">2. The most important architectural distinction</h1>
<p data-start="2659" data-end="2688">A common misunderstanding is:</p>
<blockquote data-start="2690" data-end="2745">
<p data-start="2692" data-end="2745">“The Portal authenticates the user against Azure AD.”</p>
</blockquote>
<p data-start="2747" data-end="2792">That isn't quite what your architecture does.</p>
<p data-start="2794" data-end="2802">Instead:</p>
<pre class="overflow-visible! px-0!" data-start="2804" data-end="3077"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Azure AD / ADFS / SAML
          │
          │ authenticates user
          ▼
   Duende IdentityServer
          │
          │ issues OIDC tokens
          ▼
   Investigator Portal
          │
          │ creates application session
          ▼
     Auth Cookie</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3079" data-end="3233">So <strong data-start="3082" data-end="3138">Duende IdentityServer is the Portal's OIDC Authority</strong>, while the agency's Azure AD/ADFS/SAML system is the <strong data-start="3192" data-end="3232">upstream/federated identity provider</strong>.</p>
<p data-start="3235" data-end="3367">This gives the Portal a consistent authentication interface regardless of whether the agency happens to use Azure AD, ADFS, or SAML.</p>
<h3 data-section-id="1wpelbo" data-start="3369" data-end="3419">Architecturally, this is an abstraction layer.</h3>
<p data-start="3421" data-end="3444">Without IdentityServer:</p>
<pre class="overflow-visible! px-0!" data-start="3446" data-end="3576"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal
 ├── Azure AD integration
 ├── ADFS integration
 ├── SAML integration
 ├── token handling
 └── federation logic</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3578" data-end="3598">With IdentityServer:</p>
<pre class="overflow-visible! px-0!" data-start="3600" data-end="3698"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal
   │
   │ OIDC
   ▼
IdentityServer
   │
   ├── Azure AD
   ├── ADFS
   └── SAML</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3700" data-end="3745">The Portal only needs to understand <strong data-start="3736" data-end="3744">OIDC</strong>.</p>
<hr data-start="3747" data-end="3750">
<h1 data-section-id="152pw8e" data-start="3752" data-end="3773">3. Who trusts whom?</h1>
<p data-start="3775" data-end="3836">This is probably the most important architect-level question.</p>
<p data-start="3838" data-end="3866">Think about the trust chain:</p>
<pre class="overflow-visible! px-0!" data-start="3868" data-end="4211"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 TRUST CHAIN

Agency IdP
(Azure AD / ADFS / SAML)
        │
        │ "I authenticated this user"
        ▼
Duende IdentityServer
        │
        │ "I trust the agency's assertion
        │  and issue tokens"
        ▼
Investigator Portal
        │
        │ "I trust IdentityServer"
        ▼
Application Session</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4213" data-end="4310">The Portal therefore doesn't need to understand the agency's underlying authentication mechanism.</p>
<p data-start="4312" data-end="4340">It trusts <strong data-start="4322" data-end="4339">one authority</strong>:</p>
<blockquote data-start="4342" data-end="4366">
<p data-start="4344" data-end="4366">Duende IdentityServer.</p>
</blockquote>
<hr data-start="4368" data-end="4371">
<h1 data-section-id="ak7khn" data-start="4373" data-end="4436">4. Tenant resolution — how does the system know which agency?</h1>
<p data-start="4438" data-end="4486">This is another important architectural problem.</p>
<p data-start="4488" data-end="4496">Imagine:</p>
<pre class="overflow-visible! px-0!" data-start="4498" data-end="4569"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>agency-a.portal.com
agency-b.portal.com
agency-c.portal.com</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4571" data-end="4674">All users access the same Portal application, but each agency could have a different Identity Provider.</p>
<p data-start="4676" data-end="4747">Therefore, before authentication starts, the Portal needs to determine:</p>
<blockquote data-start="4749" data-end="4800">
<p data-start="4751" data-end="4800"><strong data-start="4751" data-end="4800">Which tenant is this request associated with?</strong></p>
</blockquote>
<p data-start="4802" data-end="4852">Then TenantService provides configuration such as:</p>
<pre class="overflow-visible! px-0!" data-start="4854" data-end="4907"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Tenant
  │
  ├── Authority
  └── ClientId</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4909" data-end="4921">For example:</p>
<pre class="overflow-visible! px-0!" data-start="4923" data-end="5091"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Agency A
   │
   ├── Authority = IdentityServer-A
   └── ClientId  = Portal-A

Agency B
   │
   ├── Authority = IdentityServer-B
   └── ClientId  = Portal-B</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5093" data-end="5219">This means the authentication configuration is <strong data-start="5140" data-end="5156">tenant-aware</strong>, rather than being one globally hard-coded OIDC configuration.</p>
<hr data-start="5221" data-end="5224">
<h1 data-section-id="13qk7iz" data-start="5226" data-end="5265">5. IdP selection is a second decision</h1>
<p data-start="5267" data-end="5293">Tenant resolution answers:</p>
<blockquote data-start="5295" data-end="5341">
<p data-start="5297" data-end="5341"><strong data-start="5297" data-end="5341">Which agency configuration should I use?</strong></p>
</blockquote>
<p data-start="5343" data-end="5383">But there can still be another question:</p>
<blockquote data-start="5385" data-end="5463">
<p data-start="5387" data-end="5463"><strong data-start="5387" data-end="5463">Which identity provider inside that tenant should authenticate the user?</strong></p>
</blockquote>
<p data-start="5465" data-end="5510">Your <code data-start="5470" data-end="5496">CascadingIdpHintProvider</code> handles this.</p>
<p data-start="5512" data-end="5537">It uses a priority chain:</p>
<pre class="overflow-visible! px-0!" data-start="5539" data-end="5928"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>              IdP Hint
                 │
        ┌────────┴────────┐
        ▼                 │
   JWT claim?             │
        │ No              │
        ▼                 │
 Query-string hint?       │
        │ No              │
        ▼                 │
    Hostname              │
        │                 │
        ▼                 │
   Selected IdP           │</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5930" data-end="6010">So the architecture supports multiple ways of determining the identity provider.</p>
<p data-start="6012" data-end="6042">This is especially useful for:</p>
<ul data-start="6044" data-end="6139">
<li data-section-id="3a6nkf" data-start="6044" data-end="6056">
deep links
</li>
<li data-section-id="1n26nxy" data-start="6057" data-end="6072">
multiple IdPs
</li>
<li data-section-id="1w69gak" data-start="6073" data-end="6105">
agency-specific vanity domains
</li>
<li data-section-id="82l8ri" data-start="6106" data-end="6139">
existing authenticated contexts
</li>
</ul>
<hr data-start="6141" data-end="6144">
<h1 data-section-id="1702ja1" data-start="6146" data-end="6177">6. The actual OIDC login flow</h1>
<p data-start="6179" data-end="6230">Now let's walk through the most important sequence.</p>
<h2 data-section-id="1n2eog8" data-start="6232" data-end="6267">Step 1 — Browser requests Portal</h2>
<pre class="overflow-visible! px-0!" data-start="6269" data-end="6320"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser
   │
   │ GET /page
   ▼
Portal</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6322" data-end="6336">Portal checks:</p>
<blockquote data-start="6338" data-end="6389">
<p data-start="6340" data-end="6389">Do I already have a valid authentication session?</p>
</blockquote>
<p data-start="6391" data-end="6397">If no:</p>
<pre class="overflow-visible! px-0!" data-start="6399" data-end="6482"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>No authentication cookie
        ↓
Challenge
        ↓
Start OIDC login</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="6484" data-end="6487">
<h1 data-section-id="12kjeoa" data-start="6489" data-end="6528">7. Portal redirects to IdentityServer</h1>
<p data-start="6530" data-end="6581">The Portal generates an OIDC authorization request.</p>
<p data-start="6583" data-end="6596">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="6598" data-end="6772"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal
  │
  │ Authorization Request
  │
  │ client_id
  │ redirect_uri
  │ response_type=code
  │ scope
  │ state
  │ nonce
  │ code_challenge
  ▼
IdentityServer</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6774" data-end="6811">The important architectural point is:</p>
<h3 data-section-id="1nwzrte" data-start="6813" data-end="6862">The Portal does not send the user's password.</h3>
<p data-start="6864" data-end="6877">It only says:</p>
<blockquote data-start="6879" data-end="6970">
<p data-start="6881" data-end="6970">“IdentityServer, please authenticate this user and return an authorization result to me.”</p>
</blockquote>
<hr data-start="6972" data-end="6975">
<h1 data-section-id="25wtex" data-start="6977" data-end="7012">8. Why Authorization Code + PKCE?</h1>
<p data-start="7014" data-end="7028">The flow uses:</p>
<blockquote data-start="7030" data-end="7061">
<p data-start="7032" data-end="7061"><strong data-start="7032" data-end="7061">Authorization Code + PKCE</strong></p>
</blockquote>
<p data-start="7063" data-end="7174">Instead of directly receiving tokens in the browser, the browser receives a <strong data-start="7139" data-end="7173">short-lived authorization code</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="7176" data-end="7298"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser
   │
   │ authorization code
   ▼
Portal
   │
   │ server-to-server token exchange
   ▼
IdentityServer</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7300" data-end="7381">This is much safer than putting access tokens directly into the browser redirect.</p>
<p data-start="7383" data-end="7412">PKCE adds another protection.</p>
<p data-start="7414" data-end="7427">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="7429" data-end="7580"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Login start:

Portal creates
code_verifier
     │
     └──&gt; derives code_challenge
               │
               ▼
        IdentityServer</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7582" data-end="7588">Later:</p>
<pre class="overflow-visible! px-0!" data-start="7590" data-end="7740"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal receives code

        +

original code_verifier

        ↓

IdentityServer verifies
they belong together

        ↓

Tokens issued</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7742" data-end="7862">So an attacker who somehow obtains the authorization code cannot simply redeem it without the appropriate PKCE verifier.</p>
<hr data-start="7864" data-end="7867">
<h1 data-section-id="12jeiai" data-start="7869" data-end="7912">9. IdentityServer redirects to Agency IdP</h1>
<p data-start="7914" data-end="7944">IdentityServer now determines:</p>
<blockquote data-start="7946" data-end="8013">
<p data-start="7948" data-end="8013">“Which upstream identity provider should authenticate this user?”</p>
</blockquote>
<p data-start="8015" data-end="8027">For example:</p>
<pre class="overflow-visible! px-0!" data-start="8029" data-end="8099"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IdentityServer
      │
      │ Federation
      ▼
Azure AD</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8101" data-end="8104">or:</p>
<pre class="overflow-visible! px-0!" data-start="8106" data-end="8153"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IdentityServer
      │
      ▼
ADFS</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8155" data-end="8158">or:</p>
<pre class="overflow-visible! px-0!" data-start="8160" data-end="8211"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IdentityServer
      │
      ▼
SAML IdP</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8213" data-end="8309">The user actually enters credentials, performs MFA, etc., <strong data-start="8271" data-end="8308">at the agency's identity provider</strong>.</p>
<p data-start="8311" data-end="8354">The Portal never handles those credentials.</p>
<hr data-start="8356" data-end="8359">
<h1 data-section-id="1h6uy7p" data-start="8361" data-end="8412">10. What happens after successful authentication?</h1>
<p data-start="8414" data-end="8450">The Agency IdP tells IdentityServer:</p>
<blockquote data-start="8452" data-end="8502">
<p data-start="8454" data-end="8502">“Yes, this user has successfully authenticated.”</p>
</blockquote>
<p data-start="8504" data-end="8595">IdentityServer then builds the user's identity/claims through its profile/claims mechanism.</p>
<p data-start="8597" data-end="8639">Your architecture specifically identifies:</p>
<pre class="overflow-visible! px-0!" data-start="8641" data-end="8754"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IdentityServer
      │
      ▼
ProfileService
      │
      ▼
UserService
      │
      ▼
User claims</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8756" data-end="8874">This is important because it means the claims presented to the Portal aren't necessarily just a raw Azure AD response.</p>
<p data-start="8876" data-end="8952">IdentityServer can act as the <strong data-start="8906" data-end="8951">claims normalization and enrichment layer</strong>.</p>
<hr data-start="8954" data-end="8957">
<h1 data-section-id="1seo1x8" data-start="8959" data-end="9007">11. IdentityServer sends a code back to Portal</h1>
<p data-start="9009" data-end="9041">After successful authentication:</p>
<pre class="overflow-visible! px-0!" data-start="9043" data-end="9116"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Agency IdP
     ↓
IdentityServer
     ↓
Browser
     ↓
Portal</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9118" data-end="9143">But the browser receives:</p>
<blockquote data-start="9145" data-end="9169">
<p data-start="9147" data-end="9169"><strong data-start="9147" data-end="9169">Authorization Code</strong></p>
</blockquote>
<p data-start="9171" data-end="9199">not the access token itself.</p>
<p data-start="9201" data-end="9214">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="9216" data-end="9261"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>302 → Portal/callback?code=ABC123</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9263" data-end="9315">The code is short-lived and intended for the Portal.</p>
<hr data-start="9317" data-end="9320">
<h1 data-section-id="1g2t77j" data-start="9322" data-end="9364">12. The most important security boundary</h1>
<p data-start="9366" data-end="9394">Now comes the critical step:</p>
<pre class="overflow-visible! px-0!" data-start="9396" data-end="9509"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal Server
     │
     │ code + PKCE verifier
     │
     │ SERVER-TO-SERVER
     ▼
IdentityServer</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9511" data-end="9534">IdentityServer returns:</p>
<pre class="overflow-visible! px-0!" data-start="9536" data-end="9569"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>ID Token
Access Token</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9571" data-end="9597">This is important because:</p>
<blockquote data-start="9599" data-end="9669">
<p data-start="9601" data-end="9669"><strong data-start="9601" data-end="9669">The browser isn't responsible for performing the token exchange.</strong></p>
</blockquote>
<p data-start="9671" data-end="9702">The Portal backend performs it.</p>
<p data-start="9704" data-end="9751">That gives the architecture a clean separation:</p>
<pre class="overflow-visible! px-0!" data-start="9753" data-end="9958"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser
  = navigation + session cookie

Portal
  = authentication client + session establishment

IdentityServer
  = token issuer / federation broker

Agency IdP
  = actual user authentication</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="9960" data-end="9963">
<h1 data-section-id="ogeb5y" data-start="9965" data-end="9995">13. ID Token vs Access Token</h1>
<p data-start="9997" data-end="10029">This distinction is fundamental.</p>
<h3 data-section-id="fim58w" data-start="10031" data-end="10043">ID Token</h3>
<p data-start="10045" data-end="10053">Answers:</p>
<blockquote data-start="10055" data-end="10077">
<p data-start="10057" data-end="10077"><strong data-start="10057" data-end="10077">Who is the user?</strong></p>
</blockquote>
<p data-start="10079" data-end="10129">It represents authentication/identity information.</p>
<h3 data-section-id="1345yex" data-start="10131" data-end="10147">Access Token</h3>
<p data-start="10149" data-end="10157">Answers:</p>
<blockquote data-start="10159" data-end="10193">
<p data-start="10161" data-end="10193"><strong data-start="10161" data-end="10193">What can this client access?</strong></p>
</blockquote>
<p data-start="10195" data-end="10247">It is intended for calling protected APIs/resources.</p>
<p data-start="10249" data-end="10252">So:</p>
<pre class="overflow-visible! px-0!" data-start="10254" data-end="10329"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>ID Token
   ↓
Identity

Access Token
   ↓
Authorization to APIs</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10331" data-end="10412">Your Portal processes both and retains them as part of the authentication ticket.</p>
<hr data-start="10414" data-end="10417">
<h1 data-section-id="ou0tzf" data-start="10419" data-end="10474"><span role="text">14. What does <code data-start="10435" data-end="10453">OnTokenValidated</code> actually accomplish?</span></h1>
<p data-start="10476" data-end="10510">This is where the Portal converts:</p>
<blockquote data-start="10512" data-end="10540">
<p data-start="10514" data-end="10540">OIDC authentication result</p>
</blockquote>
<p data-start="10542" data-end="10547">into:</p>
<blockquote data-start="10549" data-end="10587">
<p data-start="10551" data-end="10587">Portal application identity/session.</p>
</blockquote>
<p data-start="10589" data-end="10600">The Portal:</p>
<h3 data-section-id="1mnx2cx" data-start="10602" data-end="10620">Reads ID Token</h3>
<p data-start="10622" data-end="10674">Keeps it for later authentication/logout operations.</p>
<h3 data-section-id="r5vmqg" data-start="10676" data-end="10698">Reads Access Token</h3>
<p data-start="10700" data-end="10757">Makes its claims available to the application's identity.</p>
<h3 data-section-id="1oqvykp" data-start="10759" data-end="10780">Normalizes claims</h3>
<p data-start="10782" data-end="10856">It removes protocol-specific claims that aren't useful to the application.</p>
<p data-start="10858" data-end="10870">For example:</p>
<pre class="overflow-visible! px-0!" data-start="10872" data-end="10932"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>iss
aud
nbf
exp
iat
nonce
c_hash
at_hash
amr
jti</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10934" data-end="10974">and retains application-relevant claims.</p>
<p data-start="10976" data-end="11032">This is essentially a <strong data-start="10998" data-end="11031">claims normalization boundary</strong>.</p>
<hr data-start="11034" data-end="11037">
<h1 data-section-id="1u6m27e" data-start="11039" data-end="11069"><span role="text">15. Why add <code data-start="11053" data-end="11068">UserIpAddress</code>?</span></h1>
<p data-start="11071" data-end="11104">The Portal additionally captures:</p>
<pre class="overflow-visible! px-0!" data-start="11106" data-end="11131"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>UserIpAddress</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11133" data-end="11221">This is application/session context rather than identity-provider authentication itself.</p>
<p data-start="11223" data-end="11239">Architecturally:</p>
<pre class="overflow-visible! px-0!" data-start="11241" data-end="11338"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IdentityServer claims
        +
Portal request context
        ↓
Application identity</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11340" data-end="11441">That allows the application session to contain both identity information and relevant portal context.</p>
<hr data-start="11443" data-end="11446">
<h1 data-section-id="ae8ytv" data-start="11448" data-end="11488">16. The Portal creates its own session</h1>
<p data-start="11490" data-end="11576">This is where many people confuse <strong data-start="11524" data-end="11539">OIDC tokens</strong> with <strong data-start="11545" data-end="11575">application authentication</strong>.</p>
<p data-start="11578" data-end="11615">After successful OIDC authentication:</p>
<pre class="overflow-visible! px-0!" data-start="11617" data-end="11766"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>OIDC Authentication
        ↓
Portal validates tokens
        ↓
Portal creates Authentication Ticket
        ↓
Portal creates Auth Cookie</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11768" data-end="11859">From this point forward, the user generally doesn't perform the OIDC flow on every request.</p>
<p data-start="11861" data-end="11869">Instead:</p>
<pre class="overflow-visible! px-0!" data-start="11871" data-end="11956"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser
   │
   │ Auth Cookie
   ▼
Portal
   │
   ▼
Authenticated Session</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="11958" data-end="11961">
<h1 data-section-id="10sqfh6" data-start="11963" data-end="12013">17. Why not simply put everything in the cookie?</h1>
<p data-start="12015" data-end="12066">Because the authentication ticket can become large.</p>
<p data-start="12068" data-end="12095">It contains things such as:</p>
<pre class="overflow-visible! px-0!" data-start="12097" data-end="12225"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Authentication Ticket
 ├── Claims
 ├── ID Token
 ├── Access Token
 ├── Session information
 └── Lifetime information</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12227" data-end="12288">Putting all of that directly into the browser cookie creates:</p>
<ul data-start="12290" data-end="12387">
<li data-section-id="k91kv6" data-start="12290" data-end="12305">
large cookies
</li>
<li data-section-id="r9x6w1" data-start="12306" data-end="12326">
large HTTP headers
</li>
<li data-section-id="ydrjsf" data-start="12327" data-end="12349">
scalability problems
</li>
<li data-section-id="esxf1w" data-start="12350" data-end="12387">
potential browser/proxy size limits
</li>
</ul>
<p data-start="12389" data-end="12446">So the architecture uses a <strong data-start="12416" data-end="12445">server-side session store</strong>.</p>
<hr data-start="12448" data-end="12451">
<h1 data-section-id="1pfnkvb" data-start="12453" data-end="12496">18. The split-cookie/session architecture</h1>
<p data-start="12498" data-end="12563">This is one of the strongest architectural aspects of the design.</p>
<pre class="overflow-visible! px-0!" data-start="12565" data-end="13251"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>              BROWSER
                 │
                 │
        ┌────────▼─────────┐
        │ Authentication   │
        │ Cookie            │
        │                   │
        │ Small reference/ │
        │ handle            │
        └────────┬─────────┘
                 │
                 │
                 ▼
          PORTAL SERVER
                 │
                 ▼
        ┌──────────────────┐
        │ Session Store    │
        │                  │
        │ Elasticsearch    │
        │                  │
        │ Full ticket      │
        │ • Claims         │
        │ • Tokens         │
        │ • Session data   │
        └──────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="13253" data-end="13262">So think:</p>
<blockquote data-start="13264" data-end="13293">
<p data-start="13266" data-end="13293"><strong data-start="13266" data-end="13293">Cookie = pointer/handle</strong></p>
</blockquote>
<blockquote data-start="13295" data-end="13339">
<p data-start="13297" data-end="13339"><strong data-start="13297" data-end="13339">Elasticsearch = actual session payload</strong></p>
</blockquote>
<p data-start="13341" data-end="13420">This is very different from a traditional self-contained authentication cookie.</p>
<hr data-start="13422" data-end="13425">
<h1 data-section-id="xzk65w" data-start="13427" data-end="13467">19. Why HttpOnly, Secure and SameSite?</h1>
<p data-start="13469" data-end="13520">The browser cookie has several security properties.</p>
<h3 data-section-id="kk9vmp" data-start="13522" data-end="13543"><span role="text"><code data-start="13526" data-end="13543">HttpOnly = true</code></span></h3>
<p data-start="13545" data-end="13603">JavaScript cannot directly read the authentication cookie.</p>
<p data-start="13605" data-end="13654">This reduces the impact of certain XSS scenarios.</p>
<pre class="overflow-visible! px-0!" data-start="13656" data-end="13728"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>JavaScript
   X
   │
   └── cannot directly read auth cookie</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="r5foe5" data-start="13730" data-end="13751"><span role="text"><code data-start="13734" data-end="13751">Secure = Always</code></span></h3>
<p data-start="13753" data-end="13784">Cookie is sent only over HTTPS.</p>
<pre class="overflow-visible! px-0!" data-start="13786" data-end="13813"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>HTTP  ❌
HTTPS ✅</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="gfjen3" data-start="13815" data-end="13835"><span role="text"><code data-start="13819" data-end="13835">SameSite = Lax</code></span></h3>
<p data-start="13837" data-end="13950">Provides additional CSRF protection while still allowing the top-level redirects needed for authentication flows.</p>
<p data-start="13952" data-end="14036">So these settings collectively reduce the attack surface around the browser session.</p>
<hr data-start="14038" data-end="14041">
<h1 data-section-id="e4l33j" data-start="14043" data-end="14078">20. Why cookie encryption matters</h1>
<p data-start="14080" data-end="14117">The cookie itself is protected using:</p>
<blockquote data-start="14119" data-end="14153">
<p data-start="14121" data-end="14153"><strong data-start="14121" data-end="14153">ASP.NET Core Data Protection</strong></p>
</blockquote>
<p data-start="14155" data-end="14168">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="14170" data-end="14304"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Authentication Ticket
        │
        ▼
Data Protection
        │
        ▼
Encrypted Cookie
        │
        ▼
Browser</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14306" data-end="14334">When the request comes back:</p>
<pre class="overflow-visible! px-0!" data-start="14336" data-end="14440"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser
   │
   ▼
Encrypted Cookie
   │
   ▼
Data Protection
   │
   ▼
Authentication Ticket</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14442" data-end="14507">Therefore, the client cannot simply modify the cookie and change:</p>
<pre class="overflow-visible! px-0!" data-start="14509" data-end="14541"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User = Administrator</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14543" data-end="14620">because the application protects the integrity/confidentiality of the ticket.</p>
<hr data-start="14622" data-end="14625">
<h1 data-section-id="19hyrdt" data-start="14627" data-end="14689">21. The biggest operational dependency: Data Protection keys</h1>
<p data-start="14691" data-end="14775">This is probably the <strong data-start="14712" data-end="14759">most important infrastructure-level concept</strong> in your design.</p>
<p data-start="14777" data-end="14794">Suppose you have:</p>
<pre class="overflow-visible! px-0!" data-start="14796" data-end="14958"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                Load Balancer
                 /        \
                /          \
               ▼            ▼
          Portal A       Portal B</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14960" data-end="14990">User logs in through Portal A.</p>
<p data-start="14992" data-end="15027">Portal A encrypts the cookie using:</p>
<pre class="overflow-visible! px-0!" data-start="15029" data-end="15051"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Key Ring A</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15053" data-end="15112">Later the load balancer sends the next request to Portal B.</p>
<p data-start="15114" data-end="15130">If Portal B has:</p>
<pre class="overflow-visible! px-0!" data-start="15132" data-end="15154"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Key Ring B</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15156" data-end="15161">then:</p>
<pre class="overflow-visible! px-0!" data-start="15163" data-end="15316"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal B
   ↓
Cannot decrypt cookie
   ↓
Session appears invalid
   ↓
User is treated as unauthenticated
   ↓
OIDC challenge
   ↓
Login again</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15318" data-end="15343">This creates the classic:</p>
<blockquote data-start="15345" data-end="15418">
<p data-start="15347" data-end="15418"><strong data-start="15347" data-end="15418">random logout / redirect loop / intermittent authentication failure</strong></p>
</blockquote>
<p data-start="15420" data-end="15428">problem.</p>
<hr data-start="15430" data-end="15433">
<h1 data-section-id="d81847" data-start="15435" data-end="15475">22. Why ARR affinity can hide this bug</h1>
<p data-start="15477" data-end="15529">This is a particularly important operational lesson.</p>
<p data-start="15531" data-end="15557">With ARR affinity enabled:</p>
<pre class="overflow-visible! px-0!" data-start="15559" data-end="15627"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User
  ↓
Portal A
  ↓
Portal A
  ↓
Portal A
  ↓
Portal A</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15629" data-end="15704">Everything appears to work because the same server keeps seeing the cookie.</p>
<p data-start="15706" data-end="15733">But with affinity disabled:</p>
<pre class="overflow-visible! px-0!" data-start="15735" data-end="15824"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User
  ↓
Load Balancer
 ┌──────┴──────┐
 ▼             ▼
Portal A    Portal B</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15826" data-end="15872">Now the problem appears if keys aren't shared.</p>
<p data-start="15874" data-end="15937">So ARR affinity didn't <strong data-start="15897" data-end="15904">fix</strong> the authentication architecture.</p>
<p data-start="15939" data-end="15987">It merely <strong data-start="15949" data-end="15986">masked the shared-key requirement</strong>.</p>
<hr data-start="15989" data-end="15992">
<h1 data-section-id="8ixgid" data-start="15994" data-end="16029">23. Correct scalable architecture</h1>
<p data-start="16031" data-end="16053">The correct design is:</p>
<pre class="overflow-visible! px-0!" data-start="16055" data-end="16416"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    Load Balancer
                  /       |       \
                 ▼        ▼        ▼
              Portal A Portal B Portal C
                 │        │        │
                 └────────┼────────┘
                          │
                          ▼
                 Shared Data Protection
                       Key Ring</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16418" data-end="16492">All instances must be able to encrypt/decrypt using the same key material.</p>
<p data-start="16494" data-end="16642">Your source identifies shared Blob Storage for the persisted key ring as the fix for the multi-instance issue. <span class="contents" data-content-reference-start="16599" data-content-reference-end="16630"></span></p>
<hr data-start="16644" data-end="16647">
<h1 data-section-id="1ktiv4p" data-start="16649" data-end="16702">24. Tenant isolation adds another security boundary</h1>
<p data-start="16704" data-end="16731">The architecture also uses:</p>
<pre class="overflow-visible! px-0!" data-start="16733" data-end="16770"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CreateProtector(tenantId)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16772" data-end="16787">for OIDC state.</p>
<p data-start="16789" data-end="16802">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="16804" data-end="16933"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Tenant A
   ↓
Tenant-specific protector
   ↓
OIDC State A


Tenant B
   ↓
Tenant-specific protector
   ↓
OIDC State B</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16935" data-end="17051">The purpose is to prevent authentication state from one tenant being usable/decryptable in another tenant's context.</p>
<p data-start="17053" data-end="17128">Architecturally, that's <strong data-start="17077" data-end="17127">tenant isolation at the cryptographic boundary</strong>.</p>
<hr data-start="17130" data-end="17133">
<h1 data-section-id="1q5oai2" data-start="17135" data-end="17185">25. Session lifetime is deliberately independent</h1>
<p data-start="17187" data-end="17233">This is another subtle but important decision.</p>
<p data-start="17235" data-end="17251">The Portal uses:</p>
<pre class="overflow-visible! px-0!" data-start="17253" data-end="17289"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>UseTokenLifetime = false</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17291" data-end="17302">That means:</p>
<blockquote data-start="17304" data-end="17394">
<p data-start="17306" data-end="17394">The Portal does not simply say “my session expires exactly when the OIDC token expires.”</p>
</blockquote>
<p data-start="17396" data-end="17424">Instead, it defines its own:</p>
<pre class="overflow-visible! px-0!" data-start="17426" data-end="17463"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>AuthCookieLifetimeSeconds</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17465" data-end="17517">and allows the session to refresh based on activity.</p>
<p data-start="17519" data-end="17532">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="17534" data-end="17718"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Token lifetime
      │
      │
      └────── independent
                       \
                        ▼
                 Portal session
                 activity window</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17720" data-end="17793">This gives the Portal control over the <strong data-start="17759" data-end="17792">application session lifecycle</strong>.</p>
<hr data-start="17795" data-end="17798">
<h1 data-section-id="544x2v" data-start="17800" data-end="17830"><span role="text">26. Why <code data-start="17810" data-end="17829">SaveTokens = true</code>?</span></h1>
<p data-start="17832" data-end="17891">Because the application may need the original tokens later.</p>
<p data-start="17893" data-end="17905">For example:</p>
<pre class="overflow-visible! px-0!" data-start="17907" data-end="18012"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Authentication Session
       │
       ├── Claims
       ├── ID Token
       └── Access Token</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18014" data-end="18115">The access token can potentially be used when the Portal needs to call downstream protected services.</p>
<p data-start="18117" data-end="18175">The ID token is also useful for logout-related operations.</p>
<hr data-start="18177" data-end="18180">
<h1 data-section-id="13p3t1u" data-start="18182" data-end="18207">27. Logout architecture</h1>
<p data-start="18209" data-end="18229">Logout isn't simply:</p>
<pre class="overflow-visible! px-0!" data-start="18231" data-end="18264"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Delete browser cookie</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18266" data-end="18287">There are two levels:</p>
<h3 data-section-id="qflev5" data-start="18289" data-end="18305">Local logout</h3>
<p data-start="18307" data-end="18336">Terminate the Portal session.</p>
<h3 data-section-id="1s10w88" data-start="18338" data-end="18358">Federated logout</h3>
<p data-start="18360" data-end="18481">Use the stored ID token/session information to initiate sign-out through IdentityServer and potentially the upstream IdP.</p>
<p data-start="18483" data-end="18496">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="18498" data-end="18694"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User clicks Logout
       │
       ▼
Portal
       │
       ├── End local session
       │
       ▼
IdentityServer
       │
       ▼
Agency IdP
       │
       ▼
SSO session terminated</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18696" data-end="18741">That's why retaining the ID token can matter.</p>
<hr data-start="18743" data-end="18746">
<h1 data-section-id="1atjv85" data-start="18748" data-end="18778">28. Session lifecycle events</h1>
<p data-start="18780" data-end="18841">The architecture doesn't treat authentication as a black box.</p>
<p data-start="18843" data-end="18883">The session store raises events such as:</p>
<pre class="overflow-visible! px-0!" data-start="18885" data-end="18928"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Login
Logout
Timeout
SSO Expiry</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18930" data-end="18970">These are published through Service Bus.</p>
<p data-start="18972" data-end="19013">So other platform components can observe:</p>
<pre class="overflow-visible! px-0!" data-start="19015" data-end="19182"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Authentication lifecycle
        │
        ▼
Service Bus
        │
        ├── Audit
        ├── Monitoring
        ├── Security
        └── Other services</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19184" data-end="19259">This makes authentication <strong data-start="19210" data-end="19258">observable and auditable across the platform</strong>.</p>
<hr data-start="19261" data-end="19264">
<h1 data-section-id="1bd1fhh" data-start="19266" data-end="19304">29. Architect-level sequence diagram</h1>
<p data-start="19306" data-end="19403">If I were presenting this in an architecture/design review, I'd simplify the entire flow to this:</p>
<pre class="overflow-visible! px-0!" data-start="19405" data-end="21353"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser        Portal       IdentityServer       Agency IdP
  │              │                │                  │
  │ GET /page    │                │                  │
  ├─────────────►│                │                  │
  │              │                │                  │
  │              │ No session     │                  │
  │              │──── OIDC ─────►│                  │
  │◄─────────────┤                │                  │
  │              │                │                  │
  │──────────────────────────────►│                  │
  │              │                │                  │
  │              │                │── Authenticate ─►│
  │              │                │                  │
  │              │                │◄── Identity ─────│
  │              │                │                  │
  │◄──────────────────────────────│                  │
  │        Authorization Code     │                  │
  │              │                │                  │
  │              │── code + PKCE ─►│                  │
  │              │                │                  │
  │              │◄─ ID + Access ─│                  │
  │              │    Tokens       │                  │
  │              │                │                  │
  │              │ Validate tokens │                  │
  │              │       ↓        │                  │
  │              │ Build identity  │                  │
  │              │       ↓        │                  │
  │              │ Create session  │                  │
  │              │       ↓        │                  │
  │◄─────────────┤ Auth Cookie     │                  │
  │              │                │                  │
  │── Cookie ───►│                │                  │
  │              │                │                  │
  │              │── Session ─────► Elasticsearch     │
  │              │                │                  │</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="21355" data-end="21358">
<h1 data-section-id="1vv3zsf" data-start="21360" data-end="21405">30. The four boundaries you should remember</h1>
<p data-start="21407" data-end="21484">As an architect, I would mentally divide the system into <strong data-start="21464" data-end="21483">four boundaries</strong>.</p>
<h3 data-section-id="genubx" data-start="21486" data-end="21511">Boundary 1 — Identity</h3>
<pre class="overflow-visible! px-0!" data-start="21513" data-end="21556"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Agency IdP
    ↓
"Who are you?"</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21558" data-end="21626">Azure AD / ADFS / SAML is responsible for authenticating the person.</p>
<h3 data-section-id="1e2lbv9" data-start="21628" data-end="21655">Boundary 2 — Federation</h3>
<pre class="overflow-visible! px-0!" data-start="21657" data-end="21718"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Agency IdP
    ↓
IdentityServer
    ↓
OIDC tokens</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21720" data-end="21806">IdentityServer normalizes/brokers the external identity into a standard OIDC contract.</p>
<h3 data-section-id="1dyroo3" data-start="21808" data-end="21851">Boundary 3 — Application Authentication</h3>
<pre class="overflow-visible! px-0!" data-start="21853" data-end="21917"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>OIDC tokens
    ↓
Portal
    ↓
Authentication Cookie</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21919" data-end="21996">The Portal converts external authentication into its own application session.</p>
<h3 data-section-id="69sw1z" data-start="21998" data-end="22037">Boundary 4 — Session Infrastructure</h3>
<pre class="overflow-visible! px-0!" data-start="22039" data-end="22114"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Cookie
   +
Data Protection
   +
Elasticsearch
   +
Shared Keys</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="22116" data-end="22184">This makes the session scalable and durable across Portal instances.</p>
<hr data-start="22186" data-end="22189">
<h1 data-section-id="nr0npf" data-start="22191" data-end="22231">31. What happens when something fails?</h1>
<p data-start="22233" data-end="22292">This is where an architect should go beyond the happy path.</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Failure | Likely symptom
-- | --
TenantService unavailable | Cannot determine correct tenant/OIDC configuration
Wrong Authority | OIDC authentication failure
Wrong ClientId | Client authentication/authorization failure
IdP unavailable | User cannot authenticate
IdentityServer unavailable | Portal cannot complete OIDC login/token exchange
ProfileService/UserService unavailable | Claims/profile resolution failure
Invalid/expired authorization code | Callback/token exchange failure
PKCE mismatch | Authorization code cannot be redeemed
Data Protection keys not shared | Random logout / redirect loop across instances
Elasticsearch session unavailable | Existing sessions may appear invalid/unavailable
Access token expired | Downstream API calls may fail
Portal session expired | User is challenged again
Federation certificate problem | Upstream IdP federation failures

</div></div>
<p data-start="23226" data-end="23323">This is a useful <strong data-start="23243" data-end="23271">operational mental model</strong>: every dependency has a distinct failure signature.</p>
<hr data-start="23325" data-end="23328">
<h1 data-section-id="xvy1rl" data-start="23330" data-end="23370">32. The biggest architectural takeaway</h1>
<p data-start="23372" data-end="23395">Don't think of this as:</p>
<blockquote data-start="23397" data-end="23431">
<p data-start="23399" data-end="23431"><strong data-start="23399" data-end="23431">“Portal → Azure AD → Login.”</strong></p>
</blockquote>
<p data-start="23433" data-end="23448">Think of it as:</p>
<pre class="overflow-visible! px-0!" data-start="23450" data-end="24549"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 FEDERATED IDENTITY
                        │
                        ▼
              ┌──────────────────┐
              │    Agency IdP    │
              │ Azure/ADFS/SAML  │
              └────────┬─────────┘
                       │
                       │ Federation
                       ▼
              ┌──────────────────┐
              │ Duende           │
              │ IdentityServer   │
              │                  │
              │ OIDC Authority   │
              └────────┬─────────┘
                       │
                       │ OIDC Code + PKCE
                       ▼
              ┌──────────────────┐
              │ Investigator     │
              │ Portal           │
              │                  │
              │ OIDC Client      │
              └────────┬─────────┘
                       │
                       │ Authentication
                       │ Cookie
                       ▼
              ┌──────────────────┐
              │ Session Store    │
              │ Elasticsearch    │
              └──────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1m0cbku" data-start="24551" data-end="24571">In one sentence:</h3>
<blockquote data-start="24573" data-end="24816">
<p data-start="24575" data-end="24816"><strong data-start="24575" data-end="24816">The Agency IdP authenticates the user, IdentityServer brokers that identity and issues OIDC tokens, and the Portal converts those tokens into its own scalable application session using a protected cookie plus server-side session storage.</strong></p>
</blockquote>
<p data-start="24818" data-end="24881">And the <strong data-start="24826" data-end="24877">single most important scalability consideration</strong> is:</p>
<blockquote data-start="24883" data-end="25097">
<p data-start="24885" data-end="25097"><strong data-start="24885" data-end="25097">All Portal instances must share the same Data Protection key ring; otherwise a load balancer can send a valid user's cookie to an instance that cannot decrypt it, causing intermittent authentication failures.</strong></p></blockquote><!--EndFragment-->
</body>
</html>