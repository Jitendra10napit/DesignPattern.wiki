<html>
<body>
<!--StartFragment--><blockquote data-start="218" data-end="394"><p data-start="220" data-end="394" class="PDq2pG_selectionAnchorContainer"><strong data-start="220" data-end="394">Authentication answers “Who are you?” Adjudication answers “Given who you are, what you are trying to do, and which resource you are acting on, are you allowed to do it?”</strong><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></p>
</blockquote>
<p data-start="396" data-end="568">Your material describes a <strong data-start="422" data-end="472">PEP/PDP architecture with ABAC characteristics</strong>, where policies are tenant-specific, resource-aware, compiled/cached, and evaluated at runtime.</p>
<hr data-start="570" data-end="573">
<h1 data-section-id="c4uhfm" data-start="575" data-end="606">1. Start with the big picture</h1>
<p data-start="608" data-end="641">The architecture looks like this:</p>
<pre class="overflow-visible! px-0!" data-start="643" data-end="3120"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                         AUTHENTICATION
                              │
                              ▼
                         Authenticated
                             User
                              │
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                         PORTAL / API                              │
│                                                                  │
│  ┌─────────────────────┐                                         │
│  │ PEP                 │                                         │
│  │ Policy Enforcement  │                                         │
│  │ Point               │                                         │
│  └──────────┬──────────┘                                         │
└─────────────┼────────────────────────────────────────────────────┘
              │
              │ "Can User U perform Privilege P
              │  on Resource R?"
              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    ADJUDICATION SERVICE                          │
│                                                                  │
│  ┌─────────────────────┐       ┌──────────────────────────────┐ │
│  │ Inquiry Service     │──────▶│ Privilege Evaluator          │ │
│  │                     │       │                              │ │
│  │ Orchestrates        │       │ Executes policy              │ │
│  │ adjudication        │       │ rules                        │ │
│  └─────────────────────┘       └───────────────┬──────────────┘ │
│                                                │                 │
└────────────────────────────────────────────────┼─────────────────┘
                                                 │
                    ┌────────────────────────────┼────────────────┐
                    │                            │                │
                    ▼                            ▼                ▼
              Policy Store                 UserService      Domain Services
              Tenant Policy                 User data        Case/Evidence
                    │                            │                │
                    └────────────────────────────┼────────────────┘
                                                 │
                                                 ▼
                                      Decision: ALLOW / DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3122" data-end="3202">The important point is that <strong data-start="3150" data-end="3201">the PEP and PDP have different responsibilities</strong>.</p>
<hr data-start="3204" data-end="3207">
<h1 data-section-id="5i3rqa" data-start="3209" data-end="3257">2. PEP vs PDP — the most important distinction</h1>
<p data-start="3259" data-end="3306">This is where I would start in a design review.</p>
<h2 data-section-id="1vdziph" data-start="3308" data-end="3341">PEP = Policy Enforcement Point</h2>
<p data-start="3343" data-end="3380">The PEP lives inside the application:</p>
<pre class="overflow-visible! px-0!" data-start="3382" data-end="3452"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>InvestigatorPortal
AdminPortal
Case &amp; Evidence
Public APIs</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3454" data-end="3519">Its job is <strong data-start="3465" data-end="3518">not to understand the entire authorization policy</strong>.</p>
<p data-start="3521" data-end="3532">Its job is:</p>
<blockquote data-start="3534" data-end="3607">
<p data-start="3536" data-end="3607">“Ask the authorization system for a decision and enforce the decision.”</p>
</blockquote>
<p data-start="3609" data-end="3621">For example:</p>
<pre class="overflow-visible! px-0!" data-start="3623" data-end="3810"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User clicks:
    Edit Evidence

       ↓

PEP asks:

Can User 123
perform EvidenceEdit
on Evidence 456?

       ↓

Adjudication
       ↓

ALLOW
       ↓

PEP permits operation</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3812" data-end="3862">The PEP is therefore the <strong data-start="3837" data-end="3861">enforcement boundary</strong>.</p>
<hr data-start="3864" data-end="3867">
<h1 data-section-id="rl8e4e" data-start="3869" data-end="3901">3. PDP = Policy Decision Point</h1>
<p data-start="3903" data-end="3939">The Adjudication Service is the PDP.</p>
<p data-start="3941" data-end="3952">Its job is:</p>
<blockquote data-start="3954" data-end="4014">
<p data-start="3956" data-end="4014"><strong data-start="3956" data-end="4014">Evaluate policy and produce an authorization decision.</strong></p>
</blockquote>
<p data-start="4016" data-end="4056">It receives something conceptually like:</p>
<pre class="overflow-visible! px-0!" data-start="4058" data-end="4164"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{
  "user": </span><span class="ͼk">"123"</span><span>,
  "privilege": </span><span class="ͼk">"EvidenceEdit"</span><span>,
  "objectId": </span><span class="ͼk">"456"</span><span>,
  "tenant": </span><span class="ͼk">"AgencyA"</span><span>
}</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p data-start="4166" data-end="4232">But it doesn't evaluate the decision using only those four fields.</p>
<p data-start="4234" data-end="4272">It builds a richer evaluation context:</p>
<pre class="overflow-visible! px-0!" data-start="4274" data-end="4699"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             Authorization Context
                     │
        ┌────────────┼─────────────┐
        ▼            ▼             ▼
      User        Resource       Action
    attributes   attributes      context
        │            │             │
        └────────────┼─────────────┘
                     ▼
                Policy Engine
                     │
                     ▼
                 ALLOW/DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4701" data-end="4756">That is why this is more sophisticated than basic RBAC.</p>
<hr data-start="4758" data-end="4761">
<h1 data-section-id="14vwc9f" data-start="4763" data-end="4795">4. Why this is not simply RBAC</h1>
<p data-start="4797" data-end="4826">A pure RBAC system might say:</p>
<pre class="overflow-visible! px-0!" data-start="4828" data-end="4920"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User
 │
 └── Role = Investigator
           │
           └── EvidenceEdit = TRUE</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4922" data-end="4932">Therefore:</p>
<blockquote data-start="4934" data-end="4967">
<p data-start="4936" data-end="4967">Investigator can edit evidence.</p>
</blockquote>
<p data-start="4969" data-end="5046">But your system can make the decision dependent on the <strong data-start="5024" data-end="5045">specific resource</strong>.</p>
<p data-start="5048" data-end="5060">For example:</p>
<pre class="overflow-visible! px-0!" data-start="5062" data-end="5228"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User:
    Sarah

Role:
    Investigator

Resource:
    Evidence #123

Case:
    Case #4471

Attributes:
    Case.Owner = Sarah
    Evidence.Status = Draft</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5230" data-end="5261">The rule might conceptually be:</p>
<pre class="overflow-visible! px-0!" data-start="5263" data-end="5378"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEdit allowed IF

User has Investigator role
AND
Case.Owner == User
AND
Evidence.Status == Draft</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5380" data-end="5383">So:</p>
<pre class="overflow-visible! px-0!" data-start="5385" data-end="5481"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Same user
     │
     ├── Evidence #123 → ALLOW
     │
     └── Evidence #999 → DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5483" data-end="5515">That's the critical distinction.</p>
<h3 data-section-id="ynol6c" data-start="5517" data-end="5525">RBAC</h3>
<blockquote data-start="5527" data-end="5545">
<p data-start="5529" data-end="5545"><strong data-start="5529" data-end="5545">Who are you?</strong></p>
</blockquote>
<h3 data-section-id="xd29as" data-start="5547" data-end="5574">ABAC-style adjudication</h3>
<blockquote data-start="5576" data-end="5696">
<p data-start="5578" data-end="5696"><strong data-start="5578" data-end="5696">Who are you + what are you trying to do + what resource are you accessing + what are the resource/user attributes?</strong></p>
</blockquote>
<hr data-start="5698" data-end="5701">
<h1 data-section-id="1wp7tda" data-start="5703" data-end="5744">5. Think of authorization as a function</h1>
<p data-start="5746" data-end="5809">At staff-engineer level, I would model the PDP conceptually as:</p>
<pre class="overflow-visible! px-0!" data-start="5811" data-end="5954"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Decision =
    Policy(
        Tenant,
        UserAttributes,
        ResourceAttributes,
        Privilege,
        Context
    )</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5956" data-end="5959">Or:</p>
<pre class="overflow-visible! px-0!" data-start="5961" data-end="6079"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Allow / Deny =
    Evaluate(
        ActivePolicy,
        User,
        Resource,
        Privilege
    )</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6081" data-end="6172">This is the mental model that makes the rest of the architecture much easier to understand.</p>
<hr data-start="6174" data-end="6177">
<h1 data-section-id="1v3orp9" data-start="6179" data-end="6230">6. What actually goes into the policy evaluation?</h1>
<p data-start="6232" data-end="6261">There are three major inputs.</p>
<h2 data-section-id="1czksac" data-start="6263" data-end="6284">A. User attributes</h2>
<p data-start="6286" data-end="6303">From UserService:</p>
<pre class="overflow-visible! px-0!" data-start="6305" data-end="6381"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User.Id
User.Roles.Name
Groups
Memberships
Other user attributes</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6383" data-end="6391">Example:</p>
<pre class="overflow-visible! px-0!" data-start="6393" data-end="6449"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User.Id = 123
User.Roles.Name = Investigator</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="6451" data-end="6454">
<h2 data-section-id="1raiwi4" data-start="6456" data-end="6481">B. Resource attributes</h2>
<p data-start="6483" data-end="6509">Loaded by domain services.</p>
<p data-start="6511" data-end="6523">For example:</p>
<pre class="overflow-visible! px-0!" data-start="6525" data-end="6622"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case.Owner
Case.Status
Case.Followers

Evidence.Status
Evidence.CaseId
Evidence.Owner</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6624" data-end="6708">This is important because <strong data-start="6650" data-end="6707">Adjudication does not necessarily own the domain data</strong>.</p>
<p data-start="6710" data-end="6759">The Case/Evidence domain understands its objects.</p>
<p data-start="6761" data-end="6801">Adjudication understands the <strong data-start="6790" data-end="6800">policy</strong>.</p>
<p data-start="6803" data-end="6833">So the architecture separates:</p>
<pre class="overflow-visible! px-0!" data-start="6835" data-end="6890"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Domain ownership
        ≠
Policy ownership</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6892" data-end="6934">That's a very good architectural boundary.</p>
<hr data-start="6936" data-end="6939">
<h2 data-section-id="ic8y49" data-start="6941" data-end="6973">C. Action / privilege context</h2>
<p data-start="6975" data-end="7035">The inquiry tells the PDP what operation we're asking about.</p>
<p data-start="7037" data-end="7049">For example:</p>
<pre class="overflow-visible! px-0!" data-start="7051" data-end="7111"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Privilege = EvidenceEdit
ObjectId  = Evidence123</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7113" data-end="7153">Therefore the complete question becomes:</p>
<blockquote data-start="7155" data-end="7261">
<p data-start="7157" data-end="7261">“Can User 123 perform EvidenceEdit against Evidence123, given the current user and resource attributes?”</p>
</blockquote>
<hr data-start="7263" data-end="7266">
<h1 data-section-id="sj6z3o" data-start="7268" data-end="7330">7. Domain data loading is a key architectural responsibility</h1>
<p data-start="7332" data-end="7382">This is a subtle but important part of the design.</p>
<p data-start="7384" data-end="7412">Suppose the policy requires:</p>
<pre class="overflow-visible! px-0!" data-start="7414" data-end="7436"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case.Owner</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7438" data-end="7468">But the inquiry only contains:</p>
<pre class="overflow-visible! px-0!" data-start="7470" data-end="7498"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceId = 123</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7500" data-end="7582">The evaluator cannot correctly execute the policy unless it knows the parent Case.</p>
<p data-start="7584" data-end="7609">Therefore the system has:</p>
<pre class="overflow-visible! px-0!" data-start="7611" data-end="7832"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Privilege inquiry
       │
       ▼
Determine required domains
       │
       ▼
Load prerequisites
       │
       ▼
Load Evidence
       │
       ▼
Load parent Case
       │
       ▼
Build evaluation context</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7834" data-end="7917">That's what the <code data-start="7850" data-end="7877">PrependPrerequisitesAsync</code> / <code data-start="7880" data-end="7897">PreloadedObject</code> concept is solving.</p>
<h3 data-section-id="1m2qrda" data-start="7919" data-end="7943">Staff-level takeaway</h3>
<blockquote data-start="7945" data-end="8122">
<p data-start="7947" data-end="8122"><strong data-start="7947" data-end="8122">The policy engine shouldn't blindly fetch arbitrary data. It should know what data the policy requires and orchestrate the necessary domain-data preload before evaluation.</strong></p>
</blockquote>
<hr data-start="8124" data-end="8127">
<h1 data-section-id="1eun4gd" data-start="8129" data-end="8184">8. Policy is data, not hard-coded authorization logic</h1>
<p data-start="8186" data-end="8237">This is another major architectural characteristic.</p>
<p data-start="8239" data-end="8307">Administrators configure a policy in the Adjudication Control Panel.</p>
<p data-start="8309" data-end="8322">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="8324" data-end="8498"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Policy
 ├── Privilege: EvidenceViewDetails
 │       └── Rule
 │
 ├── Privilege: EvidenceEdit
 │       └── Rule
 │
 └── Privilege: EvidenceDelete
         └── Rule</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8500" data-end="8629">So authorization behavior isn't necessarily something developers need to deploy every time a business authorization rule changes.</p>
<p data-start="8631" data-end="8639">Instead:</p>
<pre class="overflow-visible! px-0!" data-start="8641" data-end="8756"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Admin
  │
  ▼
Control Panel
  │
  ▼
Policy document
  │
  ▼
Policy version
  │
  ▼
Adjudication Service</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8758" data-end="8793">This is a <strong data-start="8768" data-end="8786">policy-as-data</strong> model.</p>
<hr data-start="8795" data-end="8798">
<h1 data-section-id="1ckj6px" data-start="8800" data-end="8834">9. Why policy versioning matters</h1>
<p data-start="8836" data-end="8887">Your system loads the active policy <strong data-start="8872" data-end="8886">per tenant</strong>.</p>
<p data-start="8889" data-end="8902">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="8904" data-end="8980"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Tenant A
   │
   └── Policy v17

Tenant B
   │
   └── Policy v23</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8982" data-end="8992">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="8994" data-end="9088"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Same privilege
     │
     ├── Tenant A → Rule A
     │
     └── Tenant B → Rule B</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9090" data-end="9134">This provides tenant-level policy isolation.</p>
<p data-start="9136" data-end="9194">It also means a decision should ideally be explainable as:</p>
<pre class="overflow-visible! px-0!" data-start="9196" data-end="9290"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Tenant
+
Policy Document
+
Policy Version
+
User
+
Resource
+
Privilege
=
Decision</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9292" data-end="9395">Your diagnostics include policy <code data-start="9324" data-end="9336">documentId</code> and <code data-start="9341" data-end="9350">Version</code>, which is important for exactly this reason.</p>
<hr data-start="9397" data-end="9400">
<h1 data-section-id="qfmft3" data-start="9402" data-end="9429">10. Why compile policies?</h1>
<p data-start="9431" data-end="9496">This is one of the strongest engineering decisions in the design.</p>
<p data-start="9498" data-end="9580">Imagine every authorization request requires parsing the policy JSON from scratch.</p>
<p data-start="9582" data-end="9604">You could end up with:</p>
<pre class="overflow-visible! px-0!" data-start="9606" data-end="9711"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request
  ↓
Load JSON
  ↓
Parse rule
  ↓
Interpret operators
  ↓
Build evaluation
  ↓
Execute</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9713" data-end="9731">for every request.</p>
<p data-start="9733" data-end="9750">That's expensive.</p>
<p data-start="9752" data-end="9760">Instead:</p>
<pre class="overflow-visible! px-0!" data-start="9762" data-end="9952"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             POLICY LIFECYCLE

Policy loaded
     │
     ▼
CompileRules
     │
     ▼
Executable rules
     │
     ▼
Cache by policy version
     │
     ▼
Fast runtime evaluation</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9954" data-end="9984">Then the runtime path becomes:</p>
<pre class="overflow-visible! px-0!" data-start="9986" data-end="10108"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request
   ↓
Get cached compiled policy
   ↓
Build data context
   ↓
Execute compiled lambda
   ↓
ALLOW / DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="774m9q" data-start="10110" data-end="10143">Staff-engineer interpretation</h3>
<p data-start="10145" data-end="10234">The system moves expensive work from the <strong data-start="10186" data-end="10198">hot path</strong> to the <strong data-start="10206" data-end="10233">policy-load/change path</strong>.</p>
<p data-start="10236" data-end="10266">That's a classic optimization:</p>
<blockquote data-start="10268" data-end="10307">
<p data-start="10270" data-end="10307"><strong data-start="10270" data-end="10307">Compile once, execute many times.</strong></p>
</blockquote>
<hr data-start="10309" data-end="10312">
<h1 data-section-id="8p95zy" data-start="10314" data-end="10364">11. Policy version becomes part of the cache key</h1>
<p data-start="10366" data-end="10379">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="10381" data-end="10499"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Tenant A + Policy v10
        ↓
Compiled Ruleset A10

Tenant A + Policy v11
        ↓
Compiled Ruleset A11</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10501" data-end="10521">When policy changes:</p>
<pre class="overflow-visible! px-0!" data-start="10523" data-end="10611"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Policy v10
    ↓
Policy v11
    ↓
New compilation
    ↓
New cached evaluator</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10613" data-end="10657">This gives you predictable policy evolution.</p>
<hr data-start="10659" data-end="10662">
<h1 data-section-id="ecvoi5" data-start="10664" data-end="10707"><span role="text">12. <code data-start="10670" data-end="10679">DeferTo</code> is policy inheritance/reuse</span></h1>
<p data-start="10709" data-end="10717">Suppose:</p>
<pre class="overflow-visible! px-0!" data-start="10719" data-end="10743"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEdit</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10745" data-end="10776">already has a complicated rule.</p>
<p data-start="10778" data-end="10796">Now you introduce:</p>
<pre class="overflow-visible! px-0!" data-start="10798" data-end="10830"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEditComments</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10832" data-end="10864">Instead of duplicating the rule:</p>
<pre class="overflow-visible! px-0!" data-start="10866" data-end="10976"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEditComments
    ├── role checks
    ├── ownership
    ├── status
    └── other conditions</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10978" data-end="10990">you can say:</p>
<pre class="overflow-visible! px-0!" data-start="10992" data-end="11067"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEditComments
       │
       └── DeferTo → EvidenceEdit</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11069" data-end="11082">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="11084" data-end="11188"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEditComments
        │
        ▼
EvidenceEdit rules
        │
        ▼
ALLOW / DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11190" data-end="11245">This is effectively <strong data-start="11210" data-end="11244">policy composition/inheritance</strong>.</p>
<p data-start="11247" data-end="11310">It reduces duplication and keeps related privileges consistent.</p>
<hr data-start="11312" data-end="11315">
<h1 data-section-id="i7o2rp" data-start="11317" data-end="11341">13. Disabled privilege</h1>
<p data-start="11343" data-end="11376">A disabled privilege compiles to:</p>
<pre class="overflow-visible! px-0!" data-start="11378" data-end="11395"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>false</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11397" data-end="11407">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="11409" data-end="11484"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Disabled privilege
       ↓
Compiled rule = false
       ↓
DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11486" data-end="11527">That's straightforward and deterministic.</p>
<hr data-start="11529" data-end="11532">
<h1 data-section-id="1g9or9d" data-start="11534" data-end="11581">14. Duplicate privilege definitions fail fast</h1>
<p data-start="11583" data-end="11622">Suppose a policy accidentally contains:</p>
<pre class="overflow-visible! px-0!" data-start="11624" data-end="11661"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEdit
EvidenceEdit</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11663" data-end="11702">The compiler doesn't silently pick one.</p>
<p data-start="11704" data-end="11733">It throws during compilation.</p>
<p data-start="11735" data-end="11799">That's good because ambiguous authorization rules are dangerous.</p>
<p data-start="11801" data-end="11818">The principle is:</p>
<blockquote data-start="11820" data-end="11941">
<p data-start="11822" data-end="11941"><strong data-start="11822" data-end="11941">Fail early during policy compilation rather than silently produce unpredictable authorization decisions at runtime.</strong></p>
</blockquote>
<hr data-start="11943" data-end="11946">
<h1 data-section-id="huls5m" data-start="11948" data-end="11990">15. The unusual part: fail-open behavior</h1>
<p data-start="11992" data-end="12060">This is the part I would highlight very strongly in a design review.</p>
<p data-start="12062" data-end="12077">The engine has:</p>
<pre class="overflow-visible! px-0!" data-start="12079" data-end="12128"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>No rule for privilege
        ↓
ALLOW</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12130" data-end="12143">Specifically:</p>
<pre class="overflow-visible! px-0!" data-start="12145" data-end="12176"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>PrivilegeNotPresent</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12178" data-end="12184">means:</p>
<blockquote data-start="12186" data-end="12241">
<p data-start="12188" data-end="12241">“No rule exists; assume this privilege is inherited.”</p>
</blockquote>
<p data-start="12243" data-end="12253">Similarly:</p>
<pre class="overflow-visible! px-0!" data-start="12255" data-end="12299"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>DomainNotPresent
        ↓
ALLOW</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12301" data-end="12307">means:</p>
<blockquote data-start="12309" data-end="12364">
<p data-start="12311" data-end="12364">“Required domain data wasn't available; don't block.”</p>
</blockquote>
<p data-start="12366" data-end="12397">This is <strong data-start="12374" data-end="12396">fail-open behavior</strong>.</p>
<p data-start="12399" data-end="12505">And authorization systems normally need extremely careful treatment of fail-open vs fail-closed semantics.</p>
<hr data-start="12507" data-end="12510">
<h1 data-section-id="1tvk1nm" data-start="12512" data-end="12551">16. Why this is potentially dangerous</h1>
<p data-start="12553" data-end="12562">Consider:</p>
<pre class="overflow-visible! px-0!" data-start="12564" data-end="12639"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Policy accidentally contains no rule
for EvidenceDeleteEvidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12641" data-end="12657">The engine says:</p>
<pre class="overflow-visible! px-0!" data-start="12659" data-end="12714"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>No rule
   ↓
PrivilegeNotPresent
   ↓
ALLOW</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12716" data-end="12800">Therefore a missing policy rule can potentially result in <strong data-start="12774" data-end="12789">more access</strong>, not less.</p>
<p data-start="12802" data-end="12842">That's a significant architectural risk.</p>
<p data-start="12844" data-end="12853">It means:</p>
<blockquote data-start="12855" data-end="12908">
<p data-start="12857" data-end="12908"><strong data-start="12857" data-end="12908">Policy completeness becomes a security concern.</strong></p>
</blockquote>
<p data-start="12910" data-end="12928">You cannot assume:</p>
<pre class="overflow-visible! px-0!" data-start="12930" data-end="12956"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>No rule = Deny</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12958" data-end="12981">because in this system:</p>
<pre class="overflow-visible! px-0!" data-start="12983" data-end="13022"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>No rule = Allow / inherited</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="13024" data-end="13059">according to the supplied behavior.</p>
<hr data-start="13061" data-end="13064">
<h1 data-section-id="1bs6yjl" data-start="13066" data-end="13112">17. But a broken ruleset behaves differently</h1>
<p data-start="13114" data-end="13187">There are two cases that sound similar but behave completely differently.</p>
<h3 data-section-id="15ovzru" data-start="13189" data-end="13220">Case A — Rule doesn't exist</h3>
<pre class="overflow-visible! px-0!" data-start="13222" data-end="13292"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Privilege
   ↓
No rule
   ↓
PrivilegeNotPresent
   ↓
ALLOW</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="j516ia" data-start="13294" data-end="13351">Case B — Rule exists but cannot be compiled/evaluated</h3>
<pre class="overflow-visible! px-0!" data-start="13353" data-end="13407"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Privilege
   ↓
RulesetNotPresent
   ↓
DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="13409" data-end="13412">So:</p>
<pre class="overflow-visible! px-0!" data-start="13414" data-end="13482"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Missing policy
      → ALLOW

Broken policy
      → DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="13484" data-end="13549">That distinction is critical when debugging authorization issues.</p>
<hr data-start="13551" data-end="13554">
<h1 data-section-id="19ttjbl" data-start="13556" data-end="13613">18. The most confusing scenario: UI says "no privilege"</h1>
<p data-start="13615" data-end="13665">Your document points out an important distinction.</p>
<p data-start="13667" data-end="13693">Suppose the frontend says:</p>
<blockquote data-start="13695" data-end="13742">
<p data-start="13697" data-end="13742">“There are no privileges set for objectId X.”</p>
</blockquote>
<p data-start="13744" data-end="13779">That does <strong data-start="13754" data-end="13778">not necessarily mean</strong>:</p>
<blockquote data-start="13781" data-end="13831">
<p data-start="13783" data-end="13831">“The authorization engine denied the privilege.”</p>
</blockquote>
<p data-start="13833" data-end="13845">It can mean:</p>
<pre class="overflow-visible! px-0!" data-start="13847" data-end="14030"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Object
  ↓
PEP requested privileges
  ↓
Object wasn't adjudicated / loaded
  ↓
No privilege entries returned
  ↓
Frontend sees "not found"
  ↓
UI hides/disables capability</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14032" data-end="14082">So there are two fundamentally different problems:</p>
<h3 data-section-id="1s5uvlc" data-start="14084" data-end="14123">Authorization decision = ALLOW/DENY</h3>
<p data-start="14125" data-end="14131">versus</p>
<h3 data-section-id="1engkxj" data-start="14133" data-end="14183">Authorization result = missing/not adjudicated</h3>
<p data-start="14185" data-end="14213">These must not be conflated.</p>
<hr data-start="14215" data-end="14218">
<h1 data-section-id="wa89d1" data-start="14220" data-end="14257">19. Why the batch/tree model exists</h1>
<p data-start="14259" data-end="14291">The PEP doesn't necessarily ask:</p>
<pre class="overflow-visible! px-0!" data-start="14293" data-end="14329"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Can I edit Evidence 123?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14331" data-end="14353">one request at a time.</p>
<p data-start="14355" data-end="14366">It can ask:</p>
<pre class="overflow-visible! px-0!" data-start="14368" data-end="14492"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence 123
 ├── View
 ├── Edit
 ├── Delete
 └── Share

Evidence 456
 ├── View
 ├── Edit
 ├── Delete
 └── Share</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14494" data-end="14538">So the request becomes a <strong data-start="14519" data-end="14537">privilege tree</strong>.</p>
<p data-start="14540" data-end="14553">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="14555" data-end="14843"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>PrivilegeTreeRequest
        │
        ├── Object 123
        │     ├── EvidenceView
        │     ├── EvidenceEdit
        │     └── EvidenceDelete
        │
        └── Object 456
              ├── EvidenceView
              ├── EvidenceEdit
              └── EvidenceDelete</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14845" data-end="14868">The PDP evaluates each:</p>
<pre class="overflow-visible! px-0!" data-start="14870" data-end="14900"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Object × Privilege</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14902" data-end="14944">and returns a corresponding feedback tree.</p>
<p data-start="14946" data-end="15029">This is much more efficient than making a network call for every button/capability.</p>
<hr data-start="15031" data-end="15034">
<h1 data-section-id="sw4tde" data-start="15036" data-end="15065">20. End-to-end request flow</h1>
<p data-start="15067" data-end="15101">Now let's put everything together.</p>
<pre class="overflow-visible! px-0!" data-start="15103" data-end="15591"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User
 │
 │ clicks "Edit Evidence"
 ▼
Portal UI
 │
 ▼
PEP
 │
 │ "I need EvidenceEdit
 │  for Evidence #123"
 ▼
Adjudication API
 │
 ├── Load active tenant policy
 │
 ├── Load/resolve compiled rules
 │
 ├── Determine required domain data
 │
 ├── Load Evidence/Case
 │
 ├── Load User attributes
 │
 └── Evaluate rule
          │
          ▼
       ALLOW/DENY
          │
          ▼
        PEP
          │
          ▼
      Portal/API
          │
          ▼
   Enforce decision</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15593" data-end="15648">But there is an important architectural principle here:</p>
<blockquote data-start="15650" data-end="15702">
<p data-start="15652" data-end="15702"><strong data-start="15652" data-end="15702">UI authorization is not the security boundary.</strong></p>
</blockquote>
<p data-start="15704" data-end="15840">The UI may hide the Edit button, but the backend/API PEP must enforce the authorization decision when the actual operation is attempted.</p>
<p data-start="15842" data-end="15919">Otherwise an attacker could simply bypass the UI and invoke the API directly.</p>
<hr data-start="15921" data-end="15924">
<h1 data-section-id="1kx4g3u" data-start="15926" data-end="15969">21. UI authorization vs API authorization</h1>
<p data-start="15971" data-end="15991">Think of two layers:</p>
<pre class="overflow-visible! px-0!" data-start="15993" data-end="16288"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 User
                  │
                  ▼
             Portal UI
                  │
            "Should I show
             Edit button?"
                  │
                  ▼
                PEP
                  │
                  ▼
            Adjudication</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16290" data-end="16300">But later:</p>
<pre class="overflow-visible! px-0!" data-start="16302" data-end="16481"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Attacker / Browser
       │
       │ POST /evidence/edit
       ▼
     API
       │
       ▼
      PEP
       │
       ▼
 Adjudication
       │
       ▼
    ALLOW/DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16483" data-end="16533">The second path is the <strong data-start="16506" data-end="16532">real security boundary</strong>.</p>
<p data-start="16535" data-end="16580">The UI is primarily a usability optimization.</p>
<hr data-start="16582" data-end="16585">
<h1 data-section-id="c8s47c" data-start="16587" data-end="16641">22. Why domain services participate in authorization</h1>
<p data-start="16643" data-end="16769">An interesting architectural characteristic is that the Adjudication Service doesn't necessarily own all resource information.</p>
<p data-start="16771" data-end="16779">Instead:</p>
<pre class="overflow-visible! px-0!" data-start="16781" data-end="16935"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Adjudication
     │
     ├──── UserService
     │
     ├──── Case Service
     │
     ├──── Evidence Service
     │
     └──── Request Service</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16937" data-end="17019">This is essentially a <strong data-start="16959" data-end="17018">policy orchestration layer over distributed domain data</strong>.</p>
<p data-start="17021" data-end="17035">The advantage:</p>
<ul data-start="17037" data-end="17148">
<li data-section-id="1cxrae5" data-start="17037" data-end="17083">
Domain services remain owners of their data.
</li>
<li data-section-id="fsh7x4" data-start="17084" data-end="17113">
Policy remains centralized.
</li>
<li data-section-id="1bkw5bv" data-start="17114" data-end="17148">
Rules can use domain attributes.
</li>
</ul>
<p data-start="17150" data-end="17164">The trade-off:</p>
<ul data-start="17166" data-end="17410">
<li data-section-id="17rfj3g" data-start="17166" data-end="17224">
Authorization can become dependent on multiple services.
</li>
<li data-section-id="etorvq" data-start="17225" data-end="17248">
Latency can increase.
</li>
<li data-section-id="gz9nz7" data-start="17249" data-end="17285">
Partial failures become important.
</li>
<li data-section-id="jse425" data-start="17286" data-end="17327">
Caching and preloading become critical.
</li>
<li data-section-id="1ep00rr" data-start="17328" data-end="17410">
Authorization availability becomes part of the application's availability story.
</li>
</ul>
<p data-start="17412" data-end="17482">That's exactly the kind of trade-off I'd call out as a staff engineer.</p>
<hr data-start="17484" data-end="17487">
<h1 data-section-id="llvjco" data-start="17489" data-end="17557">23. The authorization request is really a data-enrichment pipeline</h1>
<p data-start="17559" data-end="17575">At first glance:</p>
<pre class="overflow-visible! px-0!" data-start="17577" data-end="17614"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User + Privilege + Object</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17616" data-end="17629">looks simple.</p>
<p data-start="17631" data-end="17661">But internally it's more like:</p>
<pre class="overflow-visible! px-0!" data-start="17663" data-end="18172"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                Inquiry
                  │
                  ▼
          Identify required data
                  │
       ┌──────────┼───────────┐
       ▼          ▼           ▼
     User       Case       Evidence
   Service     Service      Service
       │          │           │
       └──────────┼───────────┘
                  ▼
           Evaluation Context
                  │
                  ▼
             Policy Engine
                  │
                  ▼
               Decision</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18174" data-end="18289">So Adjudication is partly an <strong data-start="18203" data-end="18227">authorization engine</strong> and partly an <strong data-start="18242" data-end="18288">authorization-context orchestration engine</strong>.</p>
<p data-start="18291" data-end="18334">That is an important architectural insight.</p>
<hr data-start="18336" data-end="18339">
<h1 data-section-id="fttjab" data-start="18341" data-end="18371">24. Performance architecture</h1>
<p data-start="18373" data-end="18411">The hot path should ideally look like:</p>
<pre class="overflow-visible! px-0!" data-start="18413" data-end="18557"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request
  │
  ├── Cached policy
  │
  ├── Available/preloaded domain data
  │
  ├── User data
  │
  ▼
Compiled rule
  │
  ▼
Decision</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18559" data-end="18571">rather than:</p>
<pre class="overflow-visible! px-0!" data-start="18573" data-end="18724"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request
  │
  ├── Download policy
  ├── Parse JSON
  ├── Compile rule
  ├── Fetch user
  ├── Fetch case
  ├── Fetch evidence
  └── Evaluate</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18726" data-end="18771">The first architecture is much more scalable.</p>
<p data-start="18773" data-end="18821">The major performance concerns therefore become:</p>
<ul data-start="18823" data-end="19027">
<li data-section-id="4c0kkz" data-start="18823" data-end="18846">
Policy cache hit rate
</li>
<li data-section-id="cyfn4h" data-start="18847" data-end="18879">
Policy invalidation/versioning
</li>
<li data-section-id="1kr9ou9" data-start="18880" data-end="18907">
Domain-data fetch latency
</li>
<li data-section-id="i28aj0" data-start="18908" data-end="18929">
UserService latency
</li>
<li data-section-id="wvvl3z" data-start="18930" data-end="18972">
Number of privileges × objects in a tree
</li>
<li data-section-id="4b539f" data-start="18973" data-end="18997">
Ruleset execution time
</li>
<li data-section-id="1vf0ymr" data-start="18998" data-end="19027">
Adjudication API throughput
</li>
</ul>
<hr data-start="19029" data-end="19032">
<h1 data-section-id="1p7sd58" data-start="19034" data-end="19061">25. Security architecture</h1>
<p data-start="19063" data-end="19118">I would describe the security model using three layers:</p>
<pre class="overflow-visible! px-0!" data-start="19120" data-end="19478"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                AUTHENTICATION
                     │
              "Who is the user?"
                     │
                     ▼
              Authorization
                     │
       "What can they do?"
                     │
                     ▼
          Resource-level policy
                     │
       "On which specific object?"</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19480" data-end="19483">So:</p>
<h3 data-section-id="kq30va" data-start="19485" data-end="19503">Authentication</h3>
<pre class="overflow-visible! px-0!" data-start="19505" data-end="19547"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User → IdentityServer → Portal</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19549" data-end="19570">establishes identity.</p>
<h3 data-section-id="1uy85y5" data-start="19572" data-end="19589">Authorization</h3>
<pre class="overflow-visible! px-0!" data-start="19591" data-end="19674"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User + Role + Resource + Privilege
              ↓
        Adjudication</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19676" data-end="19699">establishes permission.</p>
<h3 data-section-id="v97siq" data-start="19701" data-end="19716">Enforcement</h3>
<pre class="overflow-visible! px-0!" data-start="19718" data-end="19757"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>PEP
 ↓
Actual API operation</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19759" data-end="19793">ensures the decision is respected.</p>
<hr data-start="19795" data-end="19798">
<h1 data-section-id="1tr62f" data-start="19800" data-end="19841">26. The biggest architectural strengths</h1>
<p data-start="19843" data-end="19895">I would call out these strengths in a design review.</p>
<h3 data-section-id="1cr8ubs" data-start="19897" data-end="19922">1. Centralized policy</h3>
<p data-start="19924" data-end="19982">Authorization logic isn't duplicated across every service.</p>
<h3 data-section-id="1usu1xv" data-start="19984" data-end="20013">2. Tenant-specific policy</h3>
<p data-start="20015" data-end="20069">Each agency can have different authorization behavior.</p>
<h3 data-section-id="cu8ujr" data-start="20071" data-end="20106">3. Resource-aware authorization</h3>
<p data-start="20108" data-end="20122">It can answer:</p>
<blockquote data-start="20124" data-end="20176">
<p data-start="20126" data-end="20176">“Can this user edit <strong data-start="20146" data-end="20174">this particular evidence</strong>?”</p>
</blockquote>
<p data-start="20178" data-end="20195">rather than just:</p>
<blockquote data-start="20197" data-end="20230">
<p data-start="20199" data-end="20230">“Is this user an investigator?”</p>
</blockquote>
<h3 data-section-id="yzhfr2" data-start="20232" data-end="20253">4. Policy-as-data</h3>
<p data-start="20255" data-end="20344">Business authorization rules can be configured independently from application deployment.</p>
<h3 data-section-id="1v1itlh" data-start="20346" data-end="20367">5. Compiled rules</h3>
<p data-start="20369" data-end="20437">Expensive policy processing is moved away from the runtime hot path.</p>
<h3 data-section-id="z1izsa" data-start="20439" data-end="20458">6. Policy reuse</h3>
<p data-start="20460" data-end="20508"><code data-start="20460" data-end="20469">DeferTo</code> prevents unnecessary rule duplication.</p>
<h3 data-section-id="1eaefa0" data-start="20510" data-end="20536">7. Batch authorization</h3>
<p data-start="20538" data-end="20590">Privilege trees avoid excessive network round trips.</p>
<h3 data-section-id="11fje04" data-start="20592" data-end="20610">8. Diagnostics</h3>
<p data-start="20612" data-end="20681">Policy version/document information makes decisions more explainable.</p>
<hr data-start="20683" data-end="20686">
<h1 data-section-id="1c98ixc" data-start="20688" data-end="20725">27. The biggest architectural risks</h1>
<p data-start="20727" data-end="20790">As a staff engineer, I would spend equal time discussing these.</p>
<h3 data-section-id="k6wc3m" data-start="20792" data-end="20824">Risk 1 — Fail-open semantics</h3>
<pre class="overflow-visible! px-0!" data-start="20826" data-end="20891"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Missing privilege rule → ALLOW
Missing domain → ALLOW</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="20893" data-end="20942">This is potentially the biggest security concern.</p>
<hr data-start="20944" data-end="20947">
<h3 data-section-id="1svxd6x" data-start="20949" data-end="21007">Risk 2 — Authorization depends on distributed services</h3>
<pre class="overflow-visible! px-0!" data-start="21009" data-end="21069"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Adjudication
   ↓
UserService
   ↓
Case/Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21071" data-end="21127">Any dependency failure can affect authorization context.</p>
<hr data-start="21129" data-end="21132">
<h3 data-section-id="13xplc5" data-start="21134" data-end="21170">Risk 3 — Policy misconfiguration</h3>
<p data-start="21172" data-end="21307">Because policy is data-driven, an administrator can potentially create authorization behavior that differs from developer expectations.</p>
<p data-start="21309" data-end="21328">Therefore you need:</p>
<ul data-start="21330" data-end="21429">
<li data-section-id="46g3b7" data-start="21330" data-end="21349">
policy validation
</li>
<li data-section-id="1rdy4y" data-start="21350" data-end="21362">
versioning
</li>
<li data-section-id="2eev1j" data-start="21363" data-end="21376">
audit trail
</li>
<li data-section-id="1ucvn18" data-start="21377" data-end="21390">
diagnostics
</li>
<li data-section-id="15lqjcu" data-start="21391" data-end="21400">
testing
</li>
<li data-section-id="1a9pbzv" data-start="21401" data-end="21429">
safe deployment/activation
</li>
</ul>
<hr data-start="21431" data-end="21434">
<h3 data-section-id="9xh3ty" data-start="21436" data-end="21467">Risk 4 — Stale policy cache</h3>
<p data-start="21469" data-end="21492">If policy changes from:</p>
<pre class="overflow-visible! px-0!" data-start="21494" data-end="21515"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>v10 → v11</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21517" data-end="21555">all instances must eventually use v11.</p>
<p data-start="21557" data-end="21567">Otherwise:</p>
<pre class="overflow-visible! px-0!" data-start="21569" data-end="21610"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal A → v11
Portal B → v10</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21612" data-end="21658">could temporarily produce different decisions.</p>
<hr data-start="21660" data-end="21663">
<h3 data-section-id="1mqlm45" data-start="21665" data-end="21702">Risk 5 — Missing resource context</h3>
<p data-start="21704" data-end="21754">If an object isn't properly adjudicated or loaded:</p>
<pre class="overflow-visible! px-0!" data-start="21756" data-end="21787"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>No privilege result</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21789" data-end="21813">can appear to the UI as:</p>
<pre class="overflow-visible! px-0!" data-start="21815" data-end="21836"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Not found</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21838" data-end="21882">which can be mistaken for a legitimate deny.</p>
<hr data-start="21884" data-end="21887">
<h1 data-section-id="1ehxayn" data-start="21889" data-end="21939">28. How I would debug a "wrong permission" issue</h1>
<p data-start="21941" data-end="21995">This is where the architecture becomes very practical.</p>
<p data-start="21997" data-end="22030">Don't start by looking at the UI.</p>
<p data-start="22032" data-end="22058">Follow the decision chain:</p>
<pre class="overflow-visible! px-0!" data-start="22060" data-end="22583"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>1. Who is the user?
       ↓
2. Which tenant?
       ↓
3. Which policy version?
       ↓
4. Which privilege?
       ↓
5. Which object?
       ↓
6. Was the object actually adjudicated?
       ↓
7. Were prerequisite domains loaded?
       ↓
8. What user attributes were supplied?
       ↓
9. What resource attributes were supplied?
       ↓
10. Which compiled rule executed?
       ↓
11. What decision state was returned?
       ↓
12. Did PEP receive the result?
       ↓
13. Did UI interpret "missing" as "deny"?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="22585" data-end="22652">This is a <strong data-start="22595" data-end="22632">much better debugging methodology</strong> than simply asking:</p>
<blockquote data-start="22654" data-end="22689">
<p data-start="22656" data-end="22689">“Why is the Edit button missing?”</p>
</blockquote>
<hr data-start="22691" data-end="22694">
<h1 data-section-id="tcpn31" data-start="22696" data-end="22742">29. The most important debugging distinction</h1>
<p data-start="22744" data-end="22772">I would memorize this table:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Situation | Meaning | Result
-- | -- | --
Rule exists and evaluates true | Legitimate authorization | ALLOW
Rule exists and evaluates false | Legitimate denial | DENY
Privilege rule absent | Inheritance assumption | ALLOW
Required domain absent | Don't block on missing data | ALLOW
Ruleset unavailable/broken | Fail-safe behavior | DENY
Object has no privilege result | Not necessarily evaluated | UI may hide/disable

</div></div>
<p data-start="23247" data-end="23321">This explains why the system can produce seemingly contradictory symptoms.</p>
<hr data-start="23323" data-end="23326">
<h1 data-section-id="8l184s" data-start="23328" data-end="23382">30. One example that captures the whole architecture</h1>
<p data-start="23384" data-end="23392">Imagine:</p>
<pre class="overflow-visible! px-0!" data-start="23394" data-end="23507"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User: Sarah
Role: Investigator

Case #4471:
Owner = Sarah

Evidence #123:
Status = Draft
Case = #4471</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23509" data-end="23516">Policy:</p>
<pre class="overflow-visible! px-0!" data-start="23518" data-end="23623"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceEdit:

User has Investigator role
AND
Case.Owner == User
AND
Evidence.Status == Draft</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23625" data-end="23636">Sarah asks:</p>
<pre class="overflow-visible! px-0!" data-start="23638" data-end="23683"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Can I EvidenceEdit Evidence #123?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23685" data-end="23698">PDP receives:</p>
<pre class="overflow-visible! px-0!" data-start="23700" data-end="23866"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User:
    Sarah
    Role = Investigator

Resource:
    Evidence #123
    Status = Draft
    Case #4471
    Case.Owner = Sarah

Privilege:
    EvidenceEdit</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23868" data-end="23894">Compiled policy evaluates:</p>
<pre class="overflow-visible! px-0!" data-start="23896" data-end="23979"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Investigator?       YES
Case.Owner == User? YES
Evidence Draft?     YES</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23981" data-end="23991">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="23993" data-end="24010"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>ALLOW</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="24012" data-end="24045">Now suppose the evidence becomes:</p>
<pre class="overflow-visible! px-0!" data-start="24047" data-end="24077"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Status = Published</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="24079" data-end="24089">Same user.</p>
<p data-start="24091" data-end="24101">Same case.</p>
<p data-start="24103" data-end="24118">Same privilege.</p>
<p data-start="24120" data-end="24145">Different resource state.</p>
<p data-start="24147" data-end="24154">Result:</p>
<pre class="overflow-visible! px-0!" data-start="24156" data-end="24172"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>DENY</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="24174" data-end="24225">That is the essence of resource-aware adjudication.</p>
<hr data-start="24227" data-end="24230">
<h1 data-section-id="1v081z1" data-start="24232" data-end="24262">31. Senior Architect summary</h1>
<p data-start="24264" data-end="24368">If I had to explain this architecture in an interview or architecture review in <strong data-start="24344" data-end="24358">60 seconds</strong>, I'd say:</p>
<blockquote data-start="24370" data-end="25675">
<p data-start="24372" data-end="25675"><strong data-start="24372" data-end="25675">“ACP in this platform is implemented as a centralized PDP/PEP authorization architecture. The Adjudication Service is the PDP, while its PEP package is embedded in the Portal and API services. The PEP asks a resource-specific authorization question such as whether a user can perform EvidenceEdit on a particular evidence object. The PDP combines user attributes from UserService, resource attributes loaded from domain services, and the requested privilege/context, then evaluates those against the tenant's active policy. Policies are versioned, compiled into executable rules and cached, which keeps the runtime decision path fast. The model is effectively ABAC layered on top of roles because roles are only one input; the actual decision can depend on the specific case, evidence state, ownership, and other attributes. The system also supports privilege inheritance through DeferTo and batch privilege-tree evaluation. The major architectural consideration is its fail-open behavior for missing privilege rules or missing domain data, versus fail-closed behavior for broken rulesets. Therefore, when debugging permissions, you have to distinguish a genuine DENY from a missing adjudication result, because the UI may interpret an absent privilege entry as ‘not found’ and hide the capability.”</strong></p>
</blockquote>
<h3 data-section-id="19m7ban" data-start="25677" data-end="25705">The mental model to keep</h3>
<pre class="overflow-visible! px-0!" data-start="25707" data-end="26714"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    AUTHENTICATION
                         │
                         ▼
                   WHO ARE YOU?
                         │
                         ▼
               ┌──────────────────┐
               │       PEP        │
               │ "Enforce"        │
               └────────┬─────────┘
                        │
                        │ Authorization inquiry
                        ▼
               ┌──────────────────┐
               │       PDP        │
               │  Adjudication    │
               │                  │
               │ User             │
               │ + Resource       │
               │ + Privilege      │
               │ + Policy         │
               └────────┬─────────┘
                        │
                  ALLOW / DENY
                        │
                        ▼
               ┌──────────────────┐
               │       PEP        │
               │  Enforce result  │
               └──────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="26716" data-end="26729"><strong data-start="26716" data-end="26729">In short:</strong></p>
<blockquote data-start="26731" data-end="26958">
<p data-start="26733" data-end="26958"><strong data-start="26733" data-end="26958">Authentication establishes identity. Adjudication establishes authorization. PEP enforces it. PDP decides it. Domain services provide the resource facts. UserService provides identity attributes. Policy defines the rules.</strong></p>
</blockquote>
<p data-start="26960" data-end="27029" data-is-last-node="" data-is-only-node="">That separation of responsibilities is the core architectural design.</p><!--EndFragment-->
</body>
</html>