<html>
<body>
<!--StartFragment--><h1 data-section-id="y9qtio" data-start="456" data-end="516" class="PDq2pG_selectionAnchorContainer">Case &amp; Evidence Creation — Staff Engineer / Architect View<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 data-section-id="u63o6n" data-start="518" data-end="556">1. Start with the problem statement</h2>
<p data-start="558" data-end="602">I would begin an interview answer like this:</p>
<blockquote data-start="604" data-end="1257">
<p data-start="606" data-end="1257"><strong data-start="606" data-end="1257">“Case and Evidence creation is an event-driven ingestion and processing pipeline. Evidence can originate from a user upload, a third-party response, or an automated metadata-based trigger. Regardless of the entry point, the system normalizes the request through the Case &amp; Evidence service, persists the evidence as the system of record, indexes it for discovery, and asynchronously publishes an event to the Media Workflow Service for virus scanning, transcoding, and transcription. Once processing completes, the result comes back asynchronously and the Case &amp; Evidence service updates the evidence state and publishes downstream notifications.”</strong></p>
</blockquote>
<p data-start="1259" data-end="1317">That one paragraph gives the interviewer the architecture.</p>
<hr data-start="1319" data-end="1322">
<h1 data-section-id="1ibm82l" data-start="1324" data-end="1402">2. First architectural decision: multiple producers, one processing pipeline</h1>
<p data-start="1404" data-end="1456">There are <strong data-start="1414" data-end="1455">three ways evidence enters the system</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="1458" data-end="2075"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                         EVIDENCE INGESTION
                               │
              ┌────────────────┼─────────────────┐
              │                │                 │
              ▼                ▼                 ▼
        User Upload      Request Response    Trigger/Rule
              │                │                 │
              └────────────────┼─────────────────┘
                               │
                               ▼
                CreateEvidenceItemRequest
                               │
                               ▼
                  Case &amp; Evidence Service</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="iplzc0" data-start="2077" data-end="2101">Path A — User-driven</h3>
<p data-start="2103" data-end="2134">An investigator uploads a file:</p>
<pre class="overflow-visible! px-0!" data-start="2136" data-end="2209"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Browser
   ↓
Portal
   ↓
Case &amp; Evidence
   ↓
Create Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2211" data-end="2219">Example:</p>
<blockquote data-start="2221" data-end="2259">
<p data-start="2223" data-end="2259">Officer uploads a body-camera video.</p>
</blockquote>
<hr data-start="2261" data-end="2264">
<h3 data-section-id="ae3vyp" data-start="2266" data-end="2294">Path B — Response-driven</h3>
<p data-start="2296" data-end="2339">A third-party system responds to a request:</p>
<pre class="overflow-visible! px-0!" data-start="2341" data-end="2453"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Third Party
    ↓
RequestService
    ↓
Response received
    ↓
Case &amp; Evidence
    ↓
Create Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2455" data-end="2463">Example:</p>
<blockquote data-start="2465" data-end="2541">
<p data-start="2467" data-end="2541">An agency requests telecom records and the telecom provider returns files.</p>
</blockquote>
<p data-start="2543" data-end="2589">Those files can automatically become evidence.</p>
<hr data-start="2591" data-end="2594">
<h3 data-section-id="tkfi8t" data-start="2596" data-end="2620">Path C — Rule-driven</h3>
<p data-start="2622" data-end="2671">An indexed object matches an administrative rule:</p>
<pre class="overflow-visible! px-0!" data-start="2673" data-end="2764"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Metadata
   ↓
Elasticsearch
   ↓
Trigger evaluation
   ↓
Create Case / Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2766" data-end="2774">Example:</p>
<pre class="overflow-visible! px-0!" data-start="2776" data-end="2847"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SourceSystem = Telecom
RecordType = CallDetail
Agency = ABC</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2849" data-end="2878">matches a configured trigger.</p>
<hr data-start="2880" data-end="2883">
<h1 data-section-id="1tkkhu2" data-start="2885" data-end="2932">3. The most important architectural principle</h1>
<p data-start="2934" data-end="2964">All three paths converge here:</p>
<pre class="overflow-visible! px-0!" data-start="2966" data-end="3414"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                  ┌─────────────────────┐
User Upload ─────▶│                     │
                  │                     │
Request Response ─▶ CreateEvidenceItem │
                  │     Processor       │
Trigger ─────────▶│                     │
                  │                     │
                  └──────────┬──────────┘
                             │
                             ▼
                       Persist Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3416" data-end="3457">This is a very important design decision.</p>
<p data-start="3459" data-end="3483">Instead of implementing:</p>
<pre class="overflow-visible! px-0!" data-start="3485" data-end="3552"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>UserUploadHandler
RequestResponseHandler
TriggerHandler</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3554" data-end="3660">with three different persistence implementations, the system normalizes them into a common domain command.</p>
<h3 data-section-id="ivnhf7" data-start="3662" data-end="3695">Staff Engineer interpretation</h3>
<blockquote data-start="3697" data-end="3764">
<p data-start="3699" data-end="3764"><strong data-start="3699" data-end="3764">Multiple ingestion mechanisms, single domain processing path.</strong></p>
</blockquote>
<p data-start="3766" data-end="3779">This reduces:</p>
<ul data-start="3781" data-end="3909">
<li data-section-id="1wiut2o" data-start="3781" data-end="3804">
duplicated validation
</li>
<li data-section-id="lfmitw" data-start="3805" data-end="3834">
inconsistent business rules
</li>
<li data-section-id="9wqwbm" data-start="3835" data-end="3858">
inconsistent metadata
</li>
<li data-section-id="12nuz8i" data-start="3859" data-end="3882">
inconsistent auditing
</li>
<li data-section-id="1s7dxxp" data-start="3883" data-end="3909">
different event behavior
</li>
</ul>
<p data-start="3911" data-end="3956">It gives you <strong data-start="3924" data-end="3955">one canonical creation path</strong>.</p>
<hr data-start="3958" data-end="3961">
<h1 data-section-id="1nw95ec" data-start="3963" data-end="4013">4. The critical concept: Upload Item vs Evidence</h1>
<p data-start="4015" data-end="4080">This is probably the most important domain concept to understand.</p>
<p data-start="4082" data-end="4103">The system separates:</p>
<pre class="overflow-visible! px-0!" data-start="4105" data-end="4183"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>INGESTION
    ↓
UPLOAD ITEM
    ↓
PROCESSING
    ↓
CASE ATTACHMENT</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4185" data-end="4190">from:</p>
<pre class="overflow-visible! px-0!" data-start="4192" data-end="4223"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CASE
    ↓
EVIDENCE</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4225" data-end="4299">An uploaded file doesn't necessarily need to belong to a case immediately.</p>
<hr data-start="4301" data-end="4304">
<h1 data-section-id="nqmvdi" data-start="4306" data-end="4351">5. Why does the system need an Upload Item?</h1>
<p data-start="4353" data-end="4392">Imagine a third-party response arrives.</p>
<p data-start="4394" data-end="4406">You receive:</p>
<pre class="overflow-visible! px-0!" data-start="4408" data-end="4429"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>video.mp4</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4431" data-end="4454">But you don't yet know:</p>
<pre class="overflow-visible! px-0!" data-start="4456" data-end="4582"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Which case?
Should it be standalone?
Should it be a variant?
Has it passed virus scanning?
Has it been transcoded?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4584" data-end="4619">So the system can initially create:</p>
<pre class="overflow-visible! px-0!" data-start="4621" data-end="4644"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Upload Item</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4646" data-end="4679">rather than immediately creating:</p>
<pre class="overflow-visible! px-0!" data-start="4681" data-end="4706"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4708" data-end="4721">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="4723" data-end="5239"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                   FILE ARRIVES
                        │
                        ▼
                  Upload Item
                        │
              ┌─────────┴─────────┐
              │                   │
              ▼                   ▼
         Virus Scan          Transcoding
              │                   │
              └─────────┬─────────┘
                        ▼
                 Processing done
                        │
                        ▼
                  Attach to Case</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5241" data-end="5278">This is <strong data-start="5249" data-end="5277">ingest/attach decoupling</strong>.</p>
<p data-start="5280" data-end="5318">That's a strong architectural pattern.</p>
<hr data-start="5320" data-end="5323">
<h1 data-section-id="1eweqz1" data-start="5325" data-end="5363"><span role="text">6. Why <code data-start="5334" data-end="5355">IsUploadItemRequest</code> matters</span></h1>
<p data-start="5365" data-end="5403">The request effectively has two modes:</p>
<pre class="overflow-visible! px-0!" data-start="5405" data-end="5443"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IsUploadItemRequest = true</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5445" data-end="5451">means:</p>
<blockquote data-start="5453" data-end="5498">
<p data-start="5455" data-end="5498">“This file exists independently of a case.”</p>
</blockquote>
<p data-start="5500" data-end="5508">Whereas:</p>
<pre class="overflow-visible! px-0!" data-start="5510" data-end="5549"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IsUploadItemRequest = false</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5551" data-end="5557">means:</p>
<blockquote data-start="5559" data-end="5600">
<p data-start="5561" data-end="5600">“This is evidence belonging to a case.”</p>
</blockquote>
<p data-start="5602" data-end="5637">The validation rule is effectively:</p>
<pre class="overflow-visible! px-0!" data-start="5639" data-end="5702"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Valid:

IsUploadItem = true
       OR
CaseId exists</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5704" data-end="5712">Invalid:</p>
<pre class="overflow-visible! px-0!" data-start="5714" data-end="5764"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IsUploadItem = false
AND
CaseId = null</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5766" data-end="5875">This prevents the system from creating an object that is neither a valid upload item nor valid case evidence.</p>
<hr data-start="5877" data-end="5880">
<h1 data-section-id="1d4a0gh" data-start="5882" data-end="5910">7. End-to-end architecture</h1>
<p data-start="5912" data-end="5928">At a high level:</p>
<pre class="overflow-visible! px-0!" data-start="5930" data-end="7965"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>┌────────────────────────────────────────────────────────────────────┐
│                         INGESTION                                   │
│                                                                    │
│  User Upload     Request Response      Trigger / Rules             │
│       │                 │                   │                      │
└───────┼─────────────────┼───────────────────┼──────────────────────┘
        │                 │                   │
        └─────────────────┼───────────────────┘
                          ▼
              ┌─────────────────────────┐
              │ Case &amp; Evidence         │
              │                         │
              │ CreateEvidenceItem      │
              │ RequestProcessor         │
              └────────────┬────────────┘
                           │
              ┌────────────┼──────────────┐
              │            │              │
              ▼            ▼              ▼
             SQL       Elasticsearch   Service Bus
          Source of      Search/index     Event
           truth
                           │              │
                           │              ▼
                           │      ┌────────────────────┐
                           │      │ Media Workflow      │
                           │      │ Durable Functions   │
                           │      └──────────┬─────────┘
                           │                 │
                           │                 ▼
                           │            MediaService
                           │                 │
                           │                 ▼
                           │          Processed/Failed
                           │                 │
                           ◀─────────────────┘
                           │
                           ▼
                     Update Evidence
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                 Re-index       Notify</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="7967" data-end="7970">
<h1 data-section-id="1s9tc9s" data-start="7972" data-end="8004">8. Phase 1 — Evidence creation</h1>
<p data-start="8006" data-end="8111">The <code data-start="8010" data-end="8046">CreateEvidenceItemRequestProcessor</code> is effectively the <strong data-start="8066" data-end="8110">domain entry point for evidence creation</strong>.</p>
<p data-start="8113" data-end="8146">Its responsibilities are roughly:</p>
<pre class="overflow-visible! px-0!" data-start="8148" data-end="8266"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request
   ↓
Validate
   ↓
Build EvidenceItem
   ↓
Build Claims
   ↓
Persist
   ↓
Index
   ↓
Publish event</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="8268" data-end="8271">
<h1 data-section-id="gejsvc" data-start="8273" data-end="8307">9. Step 1 — Validate the request</h1>
<p data-start="8309" data-end="8340">The processor first determines:</p>
<pre class="overflow-visible! px-0!" data-start="8342" data-end="8410"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Is this an upload item?
       OR
Does it have a CaseId?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8412" data-end="8472">It also validates relevant metadata and request information.</p>
<p data-start="8474" data-end="8490">Architecturally:</p>
<blockquote data-start="8492" data-end="8555">
<p data-start="8494" data-end="8555"><strong data-start="8494" data-end="8555">Reject invalid commands before mutating persistent state.</strong></p>
</blockquote>
<hr data-start="8557" data-end="8560">
<h1 data-section-id="dddmrr" data-start="8562" data-end="8600">10. Step 2 — Build the domain object</h1>
<p data-start="8602" data-end="8645">The processor constructs an <code data-start="8630" data-end="8644">EvidenceItem</code>.</p>
<p data-start="8647" data-end="8714">The interesting part is that metadata is represented as <strong data-start="8703" data-end="8713">claims</strong>.</p>
<p data-start="8716" data-end="8728">For example:</p>
<pre class="overflow-visible! px-0!" data-start="8730" data-end="8919"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceItem
 ├── Id
 ├── CaseId
 ├── Status
 └── Claims
      ├── MediaType
      ├── SourceSystem
      ├── Agency
      ├── FileHash
      ├── UploadInformation
      └── ...</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8921" data-end="8971">This gives the platform a flexible metadata model.</p>
<hr data-start="8973" data-end="8976">
<h1 data-section-id="126yrjf" data-start="8978" data-end="8999">11. Why use claims?</h1>
<p data-start="9001" data-end="9055">Suppose different agencies provide different metadata.</p>
<p data-start="9057" data-end="9066">Agency A:</p>
<pre class="overflow-visible! px-0!" data-start="9068" data-end="9109"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SourceSystem
Agency
MediaType</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9111" data-end="9120">Agency B:</p>
<pre class="overflow-visible! px-0!" data-start="9122" data-end="9176"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SourceSystem
Agency
DeviceId
OfficerId
GPS</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9178" data-end="9244">A rigid relational schema would require frequent schema evolution.</p>
<p data-start="9246" data-end="9261">Claims provide:</p>
<pre class="overflow-visible! px-0!" data-start="9263" data-end="9286"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Key → Value</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9288" data-end="9322">and make metadata more extensible.</p>
<p data-start="9324" data-end="9395">More importantly, those claims can later be used by the trigger engine:</p>
<pre class="overflow-visible! px-0!" data-start="9397" data-end="9489"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Claim
   ↓
Attribute matching
   ↓
Trigger
   ↓
Automatic Case/Evidence creation</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9491" data-end="9530">So the claims model isn't just storage.</p>
<p data-start="9532" data-end="9583">It becomes part of the <strong data-start="9555" data-end="9582">automation architecture</strong>.</p>
<hr data-start="9585" data-end="9588">
<h1 data-section-id="yvylm9" data-start="9590" data-end="9619">12. Step 3 — Persist to SQL</h1>
<p data-start="9621" data-end="9673">SQL is the <strong data-start="9632" data-end="9652">system of record</strong> for Case &amp; Evidence.</p>
<p data-start="9675" data-end="9688">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="9690" data-end="9812"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CreateEvidenceItemRequest
          │
          ▼
       SQL DB
          │
          ▼
EvidenceItem persisted</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9814" data-end="9872">This establishes durable ownership of the evidence record.</p>
<p data-start="9874" data-end="9911">This is different from Elasticsearch.</p>
<hr data-start="9913" data-end="9916">
<h1 data-section-id="1qu6zt6" data-start="9918" data-end="9944">13. SQL vs Elasticsearch</h1>
<p data-start="9946" data-end="9991">This distinction is important for interviews.</p>
<h3 data-section-id="1xxflk8" data-start="9993" data-end="10000">SQL</h3>
<pre class="overflow-visible! px-0!" data-start="10002" data-end="10030"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>System of record</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10032" data-end="10048">Responsible for:</p>
<ul data-start="10050" data-end="10118">
<li data-section-id="1vwaacx" data-start="10050" data-end="10081">
authoritative evidence record
</li>
<li data-section-id="1asus3c" data-start="10082" data-end="10101">
case relationship
</li>
<li data-section-id="1bi8u8h" data-start="10102" data-end="10110">
claims
</li>
<li data-section-id="16n889r" data-start="10111" data-end="10118">
state
</li>
</ul>
<h3 data-section-id="ey6xwt" data-start="10120" data-end="10137">Elasticsearch</h3>
<pre class="overflow-visible! px-0!" data-start="10139" data-end="10177"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Query/index representation</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10179" data-end="10195">Responsible for:</p>
<ul data-start="10197" data-end="10259">
<li data-section-id="1m1aww6" data-start="10197" data-end="10205">
search
</li>
<li data-section-id="qch5m0" data-start="10206" data-end="10217">
filtering
</li>
<li data-section-id="1d9szr" data-start="10218" data-end="10238">
attribute matching
</li>
<li data-section-id="1h6lzza" data-start="10239" data-end="10259">
trigger evaluation
</li>
</ul>
<p data-start="10261" data-end="10271">Therefore:</p>
<pre class="overflow-visible! px-0!" data-start="10273" data-end="10304"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL ≠ Elasticsearch</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10306" data-end="10343">They have different responsibilities.</p>
<hr data-start="10345" data-end="10348">
<h1 data-section-id="akrl4p" data-start="10350" data-end="10405">14. Why not use Elasticsearch as the source of truth?</h1>
<p data-start="10407" data-end="10475">Because Elasticsearch is being used as a <strong data-start="10448" data-end="10474">query/read/index layer</strong>.</p>
<p data-start="10477" data-end="10516">The authoritative state remains in SQL.</p>
<p data-start="10518" data-end="10524">Think:</p>
<pre class="overflow-visible! px-0!" data-start="10526" data-end="10772"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             WRITE MODEL
                 │
                 ▼
                SQL
                 │
                 │ index
                 ▼
             ELASTICSEARCH
                 │
                 ▼
             READ MODEL</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10774" data-end="10868">This resembles a CQRS-style separation even if the overall system isn't necessarily full CQRS.</p>
<hr data-start="10870" data-end="10873">
<h1 data-section-id="18lulw7" data-start="10875" data-end="10914">15. Step 4 — Index into Elasticsearch</h1>
<p data-start="10916" data-end="10955">After persistence, the item is indexed.</p>
<p data-start="10957" data-end="10961">Why?</p>
<p data-start="10963" data-end="11017">Because later the system needs to answer queries like:</p>
<pre class="overflow-visible! px-0!" data-start="11019" data-end="11114"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Find evidence where:

Agency = ABC
AND
MediaType = Video
AND
SourceSystem = BodyCam</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11116" data-end="11171">And trigger processing may also depend on these claims.</p>
<p data-start="11173" data-end="11220">Therefore Elasticsearch serves two major roles:</p>
<pre class="overflow-visible! px-0!" data-start="11222" data-end="11263"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Search
  +
Trigger evaluation</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="11265" data-end="11268">
<h1 data-section-id="182trly" data-start="11270" data-end="11301">16. Step 5 — Publish an event</h1>
<p data-start="11303" data-end="11349">After creation, the system publishes an event.</p>
<p data-start="11351" data-end="11363">For example:</p>
<pre class="overflow-visible! px-0!" data-start="11365" data-end="11411"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceCreated
UploadItemCreating</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11413" data-end="11482">The event contains enough context for downstream processing, such as:</p>
<pre class="overflow-visible! px-0!" data-start="11484" data-end="11556"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceId
CaseId
CorrelationId
RequestId
IsUpload
MediaType</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11558" data-end="11563">Then:</p>
<pre class="overflow-visible! px-0!" data-start="11565" data-end="11646"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case &amp; Evidence
       │
       │ Service Bus
       ▼
Media Workflow</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11648" data-end="11704">This is where the architecture becomes <strong data-start="11687" data-end="11703">event-driven</strong>.</p>
<hr data-start="11706" data-end="11709">
<h1 data-section-id="1bypj1p" data-start="11711" data-end="11737">17. Why use Service Bus?</h1>
<p data-start="11739" data-end="11818">The Case &amp; Evidence service should not synchronously wait for media processing.</p>
<p data-start="11820" data-end="11831">Bad design:</p>
<pre class="overflow-visible! px-0!" data-start="11833" data-end="11924"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Upload
  ↓
Save DB
  ↓
Call MediaService
  ↓
Wait 5 minutes
  ↓
Return response</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11926" data-end="11939">That creates:</p>
<ul data-start="11941" data-end="12037">
<li data-section-id="1ljxa5u" data-start="11941" data-end="11969">
long-running HTTP requests
</li>
<li data-section-id="1v2fp7x" data-start="11970" data-end="11980">
coupling
</li>
<li data-section-id="wlnw8l" data-start="11981" data-end="11999">
poor scalability
</li>
<li data-section-id="14yo05s" data-start="12000" data-end="12014">
timeout risk
</li>
<li data-section-id="1cbgahw" data-start="12015" data-end="12037">
poor fault isolation
</li>
</ul>
<p data-start="12039" data-end="12047">Instead:</p>
<pre class="overflow-visible! px-0!" data-start="12049" data-end="12108"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Upload
  ↓
Persist
  ↓
Publish event
  ↓
Return</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12110" data-end="12130">Then asynchronously:</p>
<pre class="overflow-visible! px-0!" data-start="12132" data-end="12202"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Event
  ↓
Media Workflow
  ↓
Transcode / Scan
  ↓
Callback</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12204" data-end="12231">This is much more scalable.</p>
<hr data-start="12233" data-end="12236">
<h1 data-section-id="ss1ljz" data-start="12238" data-end="12268">18. Phase 2 — Media Workflow</h1>
<p data-start="12270" data-end="12301">Now the responsibility changes.</p>
<p data-start="12303" data-end="12336">The Case &amp; Evidence service says:</p>
<blockquote data-start="12338" data-end="12358">
<p data-start="12340" data-end="12358">“Evidence exists.”</p>
</blockquote>
<p data-start="12360" data-end="12392">The Media Workflow Service says:</p>
<blockquote data-start="12394" data-end="12422">
<p data-start="12396" data-end="12422">“Let's process the media.”</p>
</blockquote>
<p data-start="12424" data-end="12469">This separation is architecturally important.</p>
<pre class="overflow-visible! px-0!" data-start="12471" data-end="12682"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case &amp; Evidence
      │
      │ owns evidence
      ▼
Media Workflow
      │
      │ owns processing orchestration
      ▼
MediaService
      │
      │ actual media operations
      ▼
Processed media</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="12684" data-end="12687">
<h1 data-section-id="mlykqp" data-start="12689" data-end="12717">19. Why Durable Functions?</h1>
<p data-start="12719" data-end="12756">Media processing can be long-running.</p>
<p data-start="12758" data-end="12770">For example:</p>
<pre class="overflow-visible! px-0!" data-start="12772" data-end="12885"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>5 GB video
      ↓
Virus scan
      ↓
Transcode
      ↓
Generate transcription
      ↓
Store variants</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="12887" data-end="12921">This could take minutes or longer.</p>
<p data-start="12923" data-end="12969">A normal request/response model is unsuitable.</p>
<p data-start="12971" data-end="12997">Durable Functions provide:</p>
<ul data-start="12999" data-end="13099">
<li data-section-id="suq7bq" data-start="12999" data-end="13014">
durable state
</li>
<li data-section-id="1ggi5oz" data-start="13015" data-end="13030">
orchestration
</li>
<li data-section-id="fw5z2e" data-start="13031" data-end="13040">
retries
</li>
<li data-section-id="1kpzs0h" data-start="13041" data-end="13054">
checkpoints
</li>
<li data-section-id="idblsj" data-start="13055" data-end="13073">
restart/recovery
</li>
<li data-section-id="1k6v1hz" data-start="13074" data-end="13099">
asynchronous activities
</li>
</ul>
<p data-start="13101" data-end="13126">So if the worker crashes:</p>
<pre class="overflow-visible! px-0!" data-start="13128" data-end="13172"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Step 1 ✓
Step 2 ✓
Step 3 crashed</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="13174" data-end="13249">the orchestration can recover rather than starting everything from scratch.</p>
<hr data-start="13251" data-end="13254">
<h1 data-section-id="1lkiys6" data-start="13256" data-end="13315">20. Think of the orchestrator as a workflow state machine</h1>
<p data-start="13317" data-end="13330">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="13332" data-end="14052"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                  START
                    │
                    ▼
             Process Request
                    │
          ┌─────────┴─────────┐
          │                   │
     Virus Check?         Transcode?
          │                   │
         YES                 YES
          │                   │
          ▼                   ▼
     Virus Workflow      Composite Processing
                              │
                              ▼
                         MediaService
                              │
                              ▼
                         Transcription
                              │
          └─────────┬─────────┘
                    ▼
                  DONE</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14054" data-end="14133">The orchestrator isn't necessarily doing the CPU-heavy media processing itself.</p>
<p data-start="14135" data-end="14163">It <strong data-start="14138" data-end="14153">coordinates</strong> the work.</p>
<hr data-start="14165" data-end="14168">
<h1 data-section-id="12a8lk7" data-start="14170" data-end="14202">21. Orchestration vs execution</h1>
<p data-start="14204" data-end="14243">This is a useful interview distinction.</p>
<h3 data-section-id="11ckq2w" data-start="14245" data-end="14261">Orchestrator</h3>
<p data-start="14263" data-end="14271">Answers:</p>
<blockquote data-start="14273" data-end="14317">
<p data-start="14275" data-end="14317"><strong data-start="14275" data-end="14317">What should happen, and in what order?</strong></p>
</blockquote>
<h3 data-section-id="bdvfjx" data-start="14319" data-end="14346">Activity / MediaService</h3>
<p data-start="14348" data-end="14356">Answers:</p>
<blockquote data-start="14358" data-end="14405">
<p data-start="14360" data-end="14405"><strong data-start="14360" data-end="14405">How do I actually perform this operation?</strong></p>
</blockquote>
<p data-start="14407" data-end="14410">So:</p>
<pre class="overflow-visible! px-0!" data-start="14412" data-end="14528"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Orchestrator
    │
    ├── VirusCheck activity
    ├── Transcode activity
    └── Transcription activity</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14530" data-end="14576">This separation makes the workflow composable.</p>
<hr data-start="14578" data-end="14581">
<h1 data-section-id="1int96e" data-start="14583" data-end="14609">22. Composite Processing</h1>
<p data-start="14611" data-end="14684">If transcoding is requested, the system can execute a composite pipeline:</p>
<pre class="overflow-visible! px-0!" data-start="14686" data-end="14737"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Transcode
+
Virus Check
+
Transcription</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="14739" data-end="14861">Rather than treating these as unrelated external requests, the workflow coordinates them as a logical processing pipeline.</p>
<hr data-start="14863" data-end="14866">
<h1 data-section-id="11f2go5" data-start="14868" data-end="14900">23. Retry and failure handling</h1>
<p data-start="14902" data-end="14941">Suppose MediaService temporarily fails:</p>
<pre class="overflow-visible! px-0!" data-start="14943" data-end="15006"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Media Workflow
      ↓
MediaService
      ↓
Timeout</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15008" data-end="15071">Instead of immediately marking the evidence permanently failed:</p>
<pre class="overflow-visible! px-0!" data-start="15073" data-end="15114"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Retry
   ↓
Retry
   ↓
Success</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15116" data-end="15191">Durable orchestration provides a natural place to implement these policies.</p>
<p data-start="15193" data-end="15231">But there is an important distinction:</p>
<h3 data-section-id="1udq4ei" data-start="15233" data-end="15254">Transient failure</h3>
<pre class="overflow-visible! px-0!" data-start="15256" data-end="15332"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Network timeout
Service unavailable
Temporary dependency failure</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15334" data-end="15342">→ Retry.</p>
<h3 data-section-id="1xq6rkl" data-start="15344" data-end="15374">Permanent/business failure</h3>
<pre class="overflow-visible! px-0!" data-start="15376" data-end="15440"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Unsupported media format
Virus detected
Corrupt file</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15442" data-end="15489">→ Eventually mark processing as failed/flagged.</p>
<p data-start="15491" data-end="15533">This is a standard Staff Engineer concern:</p>
<blockquote data-start="15535" data-end="15606">
<p data-start="15537" data-end="15606"><strong data-start="15537" data-end="15606">Retry transient failures, don't blindly retry permanent failures.</strong></p>
</blockquote>
<hr data-start="15608" data-end="15611">
<h1 data-section-id="1d17mcv" data-start="15613" data-end="15637">24. Phase 3 — Callback</h1>
<p data-start="15639" data-end="15671">Once media processing completes:</p>
<pre class="overflow-visible! px-0!" data-start="15673" data-end="15786"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Media Workflow
      │
      ▼
MediaFileProcessed
      │
      │ Service Bus
      ▼
Case &amp; Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="15788" data-end="15843">This is effectively an <strong data-start="15811" data-end="15842">asynchronous callback/event</strong>.</p>
<p data-start="15845" data-end="15896">The original request does not need to remain alive.</p>
<hr data-start="15898" data-end="15901">
<h1 data-section-id="1naf6id" data-start="15903" data-end="15942">25. Case &amp; Evidence updates its state</h1>
<p data-start="15944" data-end="15986">The callback handler updates the evidence:</p>
<pre class="overflow-visible! px-0!" data-start="15988" data-end="16105"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence
   │
   ├── ProcessingStatus
   ├── TranscodedVariant
   ├── VirusScanResult
   └── Other claims</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16107" data-end="16140">Then domain events can be raised:</p>
<pre class="overflow-visible! px-0!" data-start="16142" data-end="16212"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceTranscoded
EvidenceTranscodeAvoided
EvidenceCopied</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16214" data-end="16226">And finally:</p>
<pre class="overflow-visible! px-0!" data-start="16228" data-end="16293"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Update SQL
   ↓
Re-index Elasticsearch
   ↓
Notify UI</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="16295" data-end="16298">
<h1 data-section-id="6ulgvy" data-start="16300" data-end="16336">26. Why re-index after processing?</h1>
<p data-start="16338" data-end="16384">This is another important architectural point.</p>
<p data-start="16386" data-end="16424">Initially Elasticsearch might contain:</p>
<pre class="overflow-visible! px-0!" data-start="16426" data-end="16471"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence #123
Status = Processing</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16473" data-end="16490">After processing:</p>
<pre class="overflow-visible! px-0!" data-start="16492" data-end="16573"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence #123
Status = Processed
Transcoded = true
VirusScan = Passed</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="16575" data-end="16627">Therefore the search representation must be updated.</p>
<pre class="overflow-visible! px-0!" data-start="16629" data-end="16758"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL
 │
 │ authoritative update
 ▼
Evidence = Processed
 │
 │ re-index
 ▼
Elasticsearch
 │
 ▼
Search sees latest state</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="16760" data-end="16763">
<h1 data-section-id="1ypftdu" data-start="16765" data-end="16815">27. UI notification is separate from persistence</h1>
<p data-start="16817" data-end="16875">After the backend updates the state, it can notify the UI:</p>
<pre class="overflow-visible! px-0!" data-start="16877" data-end="17014"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case &amp; Evidence
      │
      ▼
SignalR / Notification
      │
      ▼
Portal
      │
      ▼
"Evidence processing completed"</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17016" data-end="17084">This gives users near-real-time feedback without polling constantly.</p>
<hr data-start="17086" data-end="17089">
<h1 data-section-id="11ox5i0" data-start="17091" data-end="17135">28. Path B — Request → Response → Evidence</h1>
<p data-start="17137" data-end="17186">This is particularly interesting architecturally.</p>
<p data-start="17188" data-end="17197">Consider:</p>
<pre class="overflow-visible! px-0!" data-start="17199" data-end="17360"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Investigator
     │
     ▼
RequestService
     │
     ▼
Third Party
     │
     ▼
Response
     │
     ▼
RequestService
     │
     ▼
Case &amp; Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17362" data-end="17387">The response may contain:</p>
<pre class="overflow-visible! px-0!" data-start="17389" data-end="17437"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Files
Metadata
IndexItemId
RequestId</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17439" data-end="17478">Case &amp; Evidence creates an upload item.</p>
<hr data-start="17480" data-end="17483">
<h1 data-section-id="1iwyjrq" data-start="17485" data-end="17516"><span role="text">29. Why preserve <code data-start="17504" data-end="17515">RequestId</code>?</span></h1>
<p data-start="17518" data-end="17531">Traceability.</p>
<p data-start="17533" data-end="17552">You want to answer:</p>
<blockquote data-start="17554" data-end="17592">
<p data-start="17556" data-end="17592">“Where did this evidence come from?”</p>
</blockquote>
<p data-start="17594" data-end="17606">For example:</p>
<pre class="overflow-visible! px-0!" data-start="17608" data-end="17846"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence #123
      │
      └── RequestId = REQ-987
                         │
                         ▼
                  Third-party request
                         │
                         ▼
                    Response</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17848" data-end="17867">Therefore you have:</p>
<pre class="overflow-visible! px-0!" data-start="17869" data-end="17933"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Request
   ↓
Response
   ↓
Upload Item
   ↓
Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="17935" data-end="17956">This is critical for:</p>
<ul data-start="17958" data-end="18016">
<li data-section-id="168h9ad" data-start="17958" data-end="17965">
audit
</li>
<li data-section-id="d2t7g0" data-start="17966" data-end="17983">
troubleshooting
</li>
<li data-section-id="nuxsad" data-start="17984" data-end="17996">
compliance
</li>
<li data-section-id="1mdcqhz" data-start="17997" data-end="18006">
support
</li>
<li data-section-id="y6oqw5" data-start="18007" data-end="18016">
lineage
</li>
</ul>
<hr data-start="18018" data-end="18021">
<h1 data-section-id="vx2v0d" data-start="18023" data-end="18082"><span role="text">30. <code data-start="18029" data-end="18042">IndexItemId</code> is an interesting correlation mechanism</span></h1>
<p data-start="18084" data-end="18103">The system can use:</p>
<pre class="overflow-visible! px-0!" data-start="18105" data-end="18128"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IndexItemId</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18130" data-end="18188">to resolve the originating request through something like:</p>
<pre class="overflow-visible! px-0!" data-start="18190" data-end="18242"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GetDataRequestDetailsByStoredFileIdAsync</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18244" data-end="18257">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="18259" data-end="18373"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IndexItemId
     ↓
Find originating response
     ↓
Find RequestId
     ↓
Attach RequestId to Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18375" data-end="18409">This gives you end-to-end lineage.</p>
<hr data-start="18411" data-end="18414">
<h1 data-section-id="1nd9kil" data-start="18416" data-end="18443">31. Standalone vs Variant</h1>
<p data-start="18445" data-end="18519">After processing, the response can be attached according to configuration.</p>
<p data-start="18521" data-end="18534">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="18536" data-end="18678"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Response
   │
   ├── Standalone
   │      ↓
   │   New evidence
   │
   └── Variant
          ↓
      Related to existing evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="18680" data-end="18768">So the system supports different business interpretations of third-party returned files.</p>
<hr data-start="18770" data-end="18773">
<h1 data-section-id="lsuv7x" data-start="18775" data-end="18813">32. Path C — Trigger-driven creation</h1>
<p data-start="18815" data-end="18835">This is effectively:</p>
<pre class="overflow-visible! px-0!" data-start="18837" data-end="19324"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                    Elasticsearch
                         │
                         ▼
                  Indexed Item
                         │
                         ▼
                 Trigger Evaluator
                         │
             ┌───────────┴───────────┐
             │                       │
          Match                   No Match
             │                       │
             ▼                       ▼
       Create Evidence             Ignore</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19326" data-end="19355">Rules could conceptually say:</p>
<pre class="overflow-visible! px-0!" data-start="19357" data-end="19451"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IF
SourceSystem = ABC
AND
MediaType = Video
AND
Agency = XYZ

THEN
Create Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19453" data-end="19530">This is why the claims architecture and Elasticsearch index are so important.</p>
<hr data-start="19532" data-end="19535">
<h1 data-section-id="1q2rvri" data-start="19537" data-end="19585">33. The entire system is eventually consistent</h1>
<p data-start="19587" data-end="19632">This is a key Staff Engineer interview point.</p>
<p data-start="19634" data-end="19699">When a user uploads a file, several things happen asynchronously:</p>
<pre class="overflow-visible! px-0!" data-start="19701" data-end="19914"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>T0:
SQL record created

T1:
Elasticsearch indexed

T2:
Media workflow started

T3:
Virus scan completed

T4:
Transcoding completed

T5:
Evidence state updated

T6:
Search index updated

T7:
UI notified</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="19916" data-end="19993">Therefore the system is <strong data-start="19940" data-end="19992">not immediately consistent across all components</strong>.</p>
<p data-start="19995" data-end="20001">At T0:</p>
<pre class="overflow-visible! px-0!" data-start="20003" data-end="20095"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL = Created
ES = maybe not indexed yet
Media = not processed
UI = may not know</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="20097" data-end="20140">This is <strong data-start="20105" data-end="20139">eventual consistency by design</strong>.</p>
<hr data-start="20142" data-end="20145">
<h1 data-section-id="s3l2ae" data-start="20147" data-end="20198">34. This leads to an important state-machine view</h1>
<p data-start="20200" data-end="20220">Instead of thinking:</p>
<pre class="overflow-visible! px-0!" data-start="20222" data-end="20267"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence = exists / doesn't exist</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="20269" data-end="20275">think:</p>
<pre class="overflow-visible! px-0!" data-start="20277" data-end="20522"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             CREATED
                │
                ▼
           PROCESSING
           /         \
          /           \
      SUCCESS        FAILED
         │              │
         ▼              ▼
      READY           ERROR</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="20524" data-end="20588">Depending on the implementation, there may be additional states.</p>
<p data-start="20590" data-end="20626">The important architecture point is:</p>
<blockquote data-start="20628" data-end="20742">
<p data-start="20630" data-end="20742"><strong data-start="20630" data-end="20742">Media processing is asynchronous, so evidence lifecycle state must explicitly represent intermediate states.</strong></p>
</blockquote>
<hr data-start="20744" data-end="20747">
<h1 data-section-id="1w0tqs3" data-start="20749" data-end="20782">35. Dependency failure analysis</h1>
<p data-start="20784" data-end="20839">As a Staff Engineer, don't just explain the happy path.</p>
<p data-start="20841" data-end="20885">Explain what happens when dependencies fail.</p>
<h2 data-section-id="42jjbu" data-start="20887" data-end="20899">SQL fails</h2>
<pre class="overflow-visible! px-0!" data-start="20901" data-end="20975"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Create Evidence
      ↓
SQL unavailable
      ↓
Creation fails</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="20977" data-end="21035">This is a hard failure because SQL is the source of truth.</p>
<hr data-start="21037" data-end="21040">
<h2 data-section-id="vmo5sv" data-start="21042" data-end="21064">Elasticsearch fails</h2>
<p data-start="21066" data-end="21078">Potentially:</p>
<pre class="overflow-visible! px-0!" data-start="21080" data-end="21102"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL ✓
ES ✗</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21104" data-end="21108">Now:</p>
<pre class="overflow-visible! px-0!" data-start="21110" data-end="21175"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence exists
BUT
Search/index may be stale/missing</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21177" data-end="21230">This is a classic <strong data-start="21195" data-end="21229">dual-write consistency problem</strong>.</p>
<hr data-start="21232" data-end="21235">
<h1 data-section-id="34tlw4" data-start="21237" data-end="21297">36. Dual-write consistency is an important interview topic</h1>
<p data-start="21299" data-end="21320">You effectively have:</p>
<pre class="overflow-visible! px-0!" data-start="21322" data-end="21368"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Write SQL
   +
Index Elasticsearch</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21370" data-end="21384">The danger is:</p>
<pre class="overflow-visible! px-0!" data-start="21386" data-end="21419"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL succeeds
ES fails</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21421" data-end="21425">Now:</p>
<pre class="overflow-visible! px-0!" data-start="21427" data-end="21486"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Source of truth = exists
Search model = missing</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="21488" data-end="21527">That means you need a strategy such as:</p>
<ul data-start="21529" data-end="21643">
<li data-section-id="16o79ls" data-start="21529" data-end="21536">
retry
</li>
<li data-section-id="xpxrsx" data-start="21537" data-end="21567">
outbox/event-driven indexing
</li>
<li data-section-id="40nicv" data-start="21568" data-end="21584">
reconciliation
</li>
<li data-section-id="1mll5sr" data-start="21585" data-end="21593">
replay
</li>
<li data-section-id="1q3qtse" data-start="21594" data-end="21613">
dead-letter queue
</li>
<li data-section-id="i6nsl0" data-start="21614" data-end="21643">
periodic consistency repair
</li>
</ul>
<p data-start="21645" data-end="21828">Your supplied architecture states the item is indexed, but it doesn't specify the exact recovery mechanism. So I would <strong data-start="21764" data-end="21827">not claim one exists unless confirmed in the implementation</strong>.</p>
<p data-start="21830" data-end="21851">In an interview, say:</p>
<blockquote data-start="21853" data-end="21992">
<p data-start="21855" data-end="21992">“I would specifically investigate the SQL-to-Elasticsearch consistency strategy because this is a critical distributed-systems boundary.”</p>
</blockquote>
<p data-start="21994" data-end="22032">That's a strong Staff Engineer answer.</p>
<hr data-start="22034" data-end="22037">
<h1 data-section-id="oou705" data-start="22039" data-end="22064">37. Service Bus failure</h1>
<p data-start="22066" data-end="22147">If the evidence is persisted but the creation event isn't successfully delivered:</p>
<pre class="overflow-visible! px-0!" data-start="22149" data-end="22202"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL ✓
Event ✗
Media workflow never starts</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="22204" data-end="22208">Now:</p>
<pre class="overflow-visible! px-0!" data-start="22210" data-end="22265"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence = Processing
Media = never started</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="22267" data-end="22321">Again, this is why reliable messaging patterns matter.</p>
<p data-start="22323" data-end="22375">I would investigate whether the implementation uses:</p>
<pre class="overflow-visible! px-0!" data-start="22377" data-end="22409"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Transactional Outbox</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="22411" data-end="22458">or another durable publication/retry mechanism.</p>
<p data-start="22460" data-end="22509">Don't assume it does unless the code confirms it.</p>
<hr data-start="22511" data-end="22514">
<h1 data-section-id="9kda44" data-start="22516" data-end="22544">38. Media Workflow failure</h1>
<p data-start="22546" data-end="22594">If the event is consumed but MediaService fails:</p>
<pre class="overflow-visible! px-0!" data-start="22596" data-end="22647"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL ✓
Event ✓
Workflow ✓
MediaService ✗</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="22649" data-end="22701">The evidence can remain in a processing/error state.</p>
<p data-start="22703" data-end="22731">The important point is that:</p>
<blockquote data-start="22733" data-end="22803">
<p data-start="22735" data-end="22803"><strong data-start="22735" data-end="22803">Media processing failure should not destroy the evidence record.</strong></p>
</blockquote>
<p data-start="22805" data-end="22867">The evidence exists independently from the processing outcome.</p>
<p data-start="22869" data-end="22916">That is another benefit of the two-phase model.</p>
<hr data-start="22918" data-end="22921">
<h1 data-section-id="1srv9ta" data-start="22923" data-end="22951">39. RequestService failure</h1>
<p data-start="22953" data-end="22982">For the response-driven path:</p>
<pre class="overflow-visible! px-0!" data-start="22984" data-end="23052"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Third Party
     ↓
RequestService
     ↓
Case &amp; Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23054" data-end="23078">If RequestService fails:</p>
<pre class="overflow-visible! px-0!" data-start="23080" data-end="23115"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Response doesn't arrive</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23117" data-end="23167">then the evidence isn't created through that path.</p>
<p data-start="23169" data-end="23252">If the file exists but lineage lookup fails, the more interesting question becomes:</p>
<blockquote data-start="23254" data-end="23308">
<p data-start="23256" data-end="23308">Can the evidence still be created without RequestId?</p>
</blockquote>
<p data-start="23310" data-end="23481">That depends on the actual business rule and code. The supplied material establishes the traceability mechanism but doesn't establish that <code data-start="23449" data-end="23460">RequestId</code> is always mandatory.</p>
<hr data-start="23483" data-end="23486">
<h1 data-section-id="1mb3xjy" data-start="23488" data-end="23517">40. Tenant/DSG dependencies</h1>
<p data-start="23519" data-end="23542">For DSG-specific cases:</p>
<pre class="overflow-visible! px-0!" data-start="23544" data-end="23595"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence added
      ↓
DSG notification</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="23597" data-end="23688">Failure there may affect notification without necessarily invalidating the evidence itself.</p>
<p data-start="23690" data-end="23745">This illustrates an important Staff Engineer principle:</p>
<blockquote data-start="23747" data-end="23816">
<p data-start="23749" data-end="23816"><strong data-start="23749" data-end="23816">Separate core business correctness from secondary side effects.</strong></p>
</blockquote>
<p data-start="23818" data-end="23830">For example:</p>
<pre class="overflow-visible! px-0!" data-start="23832" data-end="23947"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Core:
Evidence creation
     ↓
Must succeed

Secondary:
Notification
     ↓
Should be retried/recovered</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="23949" data-end="23952">
<h1 data-section-id="hosw7g" data-start="23954" data-end="24010">41. Authentication + Authorization + Evidence creation</h1>
<p data-start="24012" data-end="24070">Now connect this to the previous architecture you studied.</p>
<p data-start="24072" data-end="24107">The end-to-end request is actually:</p>
<pre class="overflow-visible! px-0!" data-start="24109" data-end="24516"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             USER
              │
              ▼
        Authentication
              │
              ▼
      Authenticated Identity
              │
              ▼
       Authorization / ACP
              │
        "Can create?"
              │
              ▼
       Case &amp; Evidence
              │
              ▼
       Evidence Created
              │
              ▼
       Media Workflow</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="24518" data-end="24556">So the three architectural layers are:</p>
<pre class="overflow-visible! px-0!" data-start="24558" data-end="24751"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Authentication
     │
     │ Who are you?
     ▼
Authorization
     │
     │ What can you do?
     ▼
Domain Operation
     │
     │ Actually create it
     ▼
Asynchronous Processing</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="24753" data-end="24797">That's a very useful interview mental model.</p>
<hr data-start="24799" data-end="24802">
<h1 data-section-id="t9vlh5" data-start="24804" data-end="24824">42. Where ACP fits</h1>
<p data-start="24826" data-end="24842">Before creation:</p>
<pre class="overflow-visible! px-0!" data-start="24844" data-end="25005"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>User
 │
 ▼
PEP
 │
 ▼
Adjudication PDP
 │
 ▼
CanCreateEvidence?
 │
 ├── DENY → stop
 │
 └── ALLOW
       │
       ▼
CreateEvidenceItemRequestProcessor</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="25007" data-end="25043">And potentially for viewing/editing:</p>
<pre class="overflow-visible! px-0!" data-start="25045" data-end="25109"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CanViewEvidence?
CanEditEvidence?
CanDeleteEvidence?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="25111" data-end="25159">So authorization surrounds the domain operation.</p>
<hr data-start="25161" data-end="25164">
<h1 data-section-id="1vt8wbs" data-start="25166" data-end="25204">43. Why the architecture is scalable</h1>
<p data-start="25206" data-end="25255">There are several independent scaling boundaries:</p>
<pre class="overflow-visible! px-0!" data-start="25257" data-end="25679"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 ┌───────────────┐
                 │ Case &amp; Evidence│
                 └───────┬───────┘
                         │
                    Service Bus
                         │
                         ▼
                 ┌───────────────┐
                 │ Media Workflow│
                 └───────┬───────┘
                         │
                         ▼
                    MediaService</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="25681" data-end="25749">Case creation doesn't need to scale identically to media processing.</p>
<p data-start="25751" data-end="25763">For example:</p>
<pre class="overflow-visible! px-0!" data-start="25765" data-end="25910"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>1000 uploads/hour
       ↓
Case &amp; Evidence handles ingestion

       ↓

100 large videos
       ↓
Media Workflow scales independently</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="25912" data-end="25963">This is a major benefit of asynchronous decoupling.</p>
<hr data-start="25965" data-end="25968">
<h1 data-section-id="1tx4mop" data-start="25970" data-end="26024">44. But decoupling introduces operational complexity</h1>
<p data-start="26026" data-end="26036">You trade:</p>
<pre class="overflow-visible! px-0!" data-start="26038" data-end="26072"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Synchronous simplicity</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="26074" data-end="26078">for:</p>
<pre class="overflow-visible! px-0!" data-start="26080" data-end="26115"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Distributed scalability</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="26117" data-end="26145">Now you need to think about:</p>
<ul data-start="26147" data-end="26309">
<li data-section-id="70amxl" data-start="26147" data-end="26168">
message duplication
</li>
<li data-section-id="1oibl52" data-start="26169" data-end="26179">
ordering
</li>
<li data-section-id="fw5z2e" data-start="26180" data-end="26189">
retries
</li>
<li data-section-id="19srvlz" data-start="26190" data-end="26212">
dead-letter messages
</li>
<li data-section-id="19mzxw7" data-start="26213" data-end="26226">
idempotency
</li>
<li data-section-id="1v4yf2m" data-start="26227" data-end="26244">
correlation IDs
</li>
<li data-section-id="12muh2q" data-start="26245" data-end="26267">
eventual consistency
</li>
<li data-section-id="1mll5sr" data-start="26268" data-end="26276">
replay
</li>
<li data-section-id="40nicv" data-start="26277" data-end="26293">
reconciliation
</li>
<li data-section-id="1hkhtyt" data-start="26294" data-end="26309">
observability
</li>
</ul>
<p data-start="26311" data-end="26371">These are exactly the areas a Staff Engineer should discuss.</p>
<hr data-start="26373" data-end="26376">
<h1 data-section-id="15ty4h8" data-start="26378" data-end="26429">45. Idempotency — an important interview question</h1>
<p data-start="26431" data-end="26454">An interviewer may ask:</p>
<blockquote data-start="26456" data-end="26524">
<p data-start="26458" data-end="26524">“What happens if the Service Bus delivers the same message twice?”</p>
</blockquote>
<p data-start="26526" data-end="26544">You need to avoid:</p>
<pre class="overflow-visible! px-0!" data-start="26546" data-end="26635"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceCreated event
       ↓
Media processing
       ↓
duplicate processing</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="26637" data-end="26717">The architecture should ideally make processing idempotent using something like:</p>
<pre class="overflow-visible! px-0!" data-start="26719" data-end="26781"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceId
+
WorkflowInstanceId
+
Processing state</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="26783" data-end="26818">or another deduplication mechanism.</p>
<p data-start="26820" data-end="27006">The supplied description doesn't explicitly confirm the exact idempotency implementation, so frame this as a <strong data-start="26929" data-end="26957">design concern to verify</strong>, rather than claiming a specific implementation.</p>
<hr data-start="27008" data-end="27011">
<h1 data-section-id="1ijz3fw" data-start="27013" data-end="27034">46. Correlation IDs</h1>
<p data-start="27036" data-end="27053">You already have:</p>
<pre class="overflow-visible! px-0!" data-start="27055" data-end="27113"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CorrelationId
RequestId
EvidenceId
IndexItemId</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="27115" data-end="27168">These are extremely valuable in a distributed system.</p>
<p data-start="27170" data-end="27221">A production troubleshooting trace could look like:</p>
<pre class="overflow-visible! px-0!" data-start="27223" data-end="27397"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CorrelationId = ABC123

Request
  ↓
RequestService
  ↓
CreateEvidence
  ↓
SQL
  ↓
Service Bus
  ↓
Media Workflow
  ↓
MediaService
  ↓
Callback
  ↓
Evidence Update</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="27399" data-end="27478">Without correlation IDs, debugging such a workflow becomes extremely difficult.</p>
<hr data-start="27480" data-end="27483">
<h1 data-section-id="xyhg6x" data-start="27485" data-end="27510">47. Observability model</h1>
<p data-start="27512" data-end="27585">For a Staff Engineer interview, I would explicitly mention three pillars.</p>
<h3 data-section-id="ynkki9" data-start="27587" data-end="27595">Logs</h3>
<pre class="overflow-visible! px-0!" data-start="27597" data-end="27670"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EvidenceId
RequestId
CorrelationId
TenantId
WorkflowId
Status</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1nnvfrl" data-start="27672" data-end="27683">Metrics</h3>
<p data-start="27685" data-end="27694">Examples:</p>
<pre class="overflow-visible! px-0!" data-start="27696" data-end="27860"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Evidence creation latency
Media processing duration
Virus scan failures
Transcode failures
Service Bus backlog
Workflow retry count
ES indexing failures</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="13ca99t" data-start="27862" data-end="27885">Distributed tracing</h3>
<pre class="overflow-visible! px-0!" data-start="27887" data-end="27991"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Portal
  → Case&amp;Evidence
  → ServiceBus
  → MediaWorkflow
  → MediaService
  → Case&amp;Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="27993" data-end="28048">This lets you follow one evidence item across services.</p>
<hr data-start="28050" data-end="28053">
<h1 data-section-id="75a3x3" data-start="28055" data-end="28075">48. Data ownership</h1>
<p data-start="28077" data-end="28101">Another interview topic:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Component | Owns
-- | --
Case & Evidence | Case/Evidence authoritative state
Elasticsearch | Search/index representation
RequestService | Requests/responses
Media Workflow | Processing orchestration
MediaService | Media transformation/processing
Service Bus | Event transport
Adjudication | Authorization policy/decision

</div></div>
<p data-start="28459" data-end="28539">This is a strong architecture because responsibilities are reasonably separated.</p>
<hr data-start="28541" data-end="28544">
<h1 data-section-id="16n6xa7" data-start="28546" data-end="28583">49. The architecture in one diagram</h1>
<p data-start="28585" data-end="28641">Here's the diagram I would keep in your interview notes:</p>
<pre class="overflow-visible! px-0!" data-start="28643" data-end="30874"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                         USER / SYSTEM
                              │
                 ┌────────────┴────────────┐
                 │                         │
            User Upload              Automated Source
                 │                    / Request / Rule
                 │                         │
                 └────────────┬────────────┘
                              ▼
                    ┌─────────────────────┐
                    │ Authorization / ACP │
                    │       PEP/PDP       │
                    └──────────┬──────────┘
                               │ ALLOW
                               ▼
              ┌─────────────────────────────────┐
              │      CASE &amp; EVIDENCE             │
              │                                   │
              │ CreateEvidenceItemProcessor       │
              └───────────────┬───────────────────┘
                              │
                    ┌─────────┼─────────┐
                    │         │         │
                    ▼         ▼         ▼
                   SQL       ES     Service Bus
                 SOURCE     SEARCH      EVENT
                  TRUTH     MODEL        │
                    │         │          │
                    │         │          ▼
                    │         │   ┌──────────────────┐
                    │         │   │ Media Workflow   │
                    │         │   │ Durable Functions │
                    │         │   └────────┬─────────┘
                    │         │            │
                    │         │            ▼
                    │         │     ┌──────────────┐
                    │         │     │ MediaService │
                    │         │     └──────┬───────┘
                    │         │            │
                    │         │     Processed/Failed
                    │         │            │
                    │         ◀────────────┘
                    │         │
                    ▼         ▼
               Authoritative  Updated
                  State       Search Index
                    │
                    ▼
              Notifications
                    │
                    ▼
                    UI</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="30876" data-end="30879">
<h1 data-section-id="1cu1vh5" data-start="30881" data-end="30932">50. The Staff Engineer way to describe the design</h1>
<p data-start="30934" data-end="30994">I would summarize the architecture using <strong data-start="30975" data-end="30993">six principles</strong>.</p>
<h3 data-section-id="12tml5k" data-start="30996" data-end="31037">1. Normalize multiple ingestion paths</h3>
<pre class="overflow-visible! px-0!" data-start="31039" data-end="31093"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Many producers
     ↓
One domain processor</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="dzt842" data-start="31095" data-end="31133">2. Separate ingest from attachment</h3>
<pre class="overflow-visible! px-0!" data-start="31135" data-end="31197"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Upload Item
     ↓
Processing
     ↓
Case Evidence</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1qf36ae" data-start="31199" data-end="31247">3. Separate source of truth from query model</h3>
<pre class="overflow-visible! px-0!" data-start="31249" data-end="31308"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>SQL → authoritative
ES  → searchable projection</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1ik5ur9" data-start="31310" data-end="31342">4. Decouple heavy processing</h3>
<pre class="overflow-visible! px-0!" data-start="31344" data-end="31392"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>CAE
 ↓
Service Bus
 ↓
Media Workflow</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="qo5ncc" data-start="31394" data-end="31426">5. Use durable orchestration</h3>
<pre class="overflow-visible! px-0!" data-start="31428" data-end="31491"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Long-running media work
        ↓
Durable Functions</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="14dcv5n" data-start="31493" data-end="31528">6. Embrace eventual consistency</h3>
<pre class="overflow-visible! px-0!" data-start="31530" data-end="31600"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Create
 ↓
Index
 ↓
Process
 ↓
Callback
 ↓
Update
 ↓
Notify</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="31602" data-end="31605">
<h1 data-section-id="1876z98" data-start="31607" data-end="31660">51. The interview questions you should be ready for</h1>
<p data-start="31662" data-end="31773">If you're preparing for a <strong data-start="31688" data-end="31725">Senior Architect / Staff Engineer</strong> interview, I would expect questions like these.</p>
<h3 data-section-id="1u244tv" data-start="31775" data-end="31791">Architecture</h3>
<p data-start="31793" data-end="31835"><strong data-start="31793" data-end="31835">Q: Why are there three creation paths?</strong></p>
<blockquote data-start="31837" data-end="32034">
<p data-start="31839" data-end="32034">Because evidence can originate from interactive users, external responses, or automated metadata-driven processes. They converge into one canonical processor to prevent business-rule duplication.</p>
</blockquote>
<hr data-start="32036" data-end="32039">
<p data-start="32041" data-end="32074"><strong data-start="32041" data-end="32074">Q: Why introduce Upload Item?</strong></p>
<blockquote data-start="32076" data-end="32233">
<p data-start="32078" data-end="32233">To decouple file ingestion from case attachment. A file can be persisted and processed before the system determines or performs its final case association.</p>
</blockquote>
<hr data-start="32235" data-end="32238">
<p data-start="32240" data-end="32292"><strong data-start="32240" data-end="32292">Q: Why Service Bus instead of synchronous calls?</strong></p>
<blockquote data-start="32294" data-end="32496">
<p data-start="32296" data-end="32496">Media processing is long-running and resource-intensive. Asynchronous messaging isolates availability and scaling boundaries and prevents the Case &amp; Evidence request from waiting for media processing.</p>
</blockquote>
<hr data-start="32498" data-end="32501">
<p data-start="32503" data-end="32532"><strong data-start="32503" data-end="32532">Q: Why Durable Functions?</strong></p>
<blockquote data-start="32534" data-end="32684">
<p data-start="32536" data-end="32684">The workflow is long-running and multi-step, so durable orchestration provides state persistence, retries, checkpoints and recovery across failures.</p>
</blockquote>
<hr data-start="32686" data-end="32689">
<h3 data-section-id="1qscegz" data-start="32691" data-end="32714">Distributed systems</h3>
<p data-start="32716" data-end="32776"><strong data-start="32716" data-end="32776">Q: What happens if SQL succeeds but Elasticsearch fails?</strong></p>
<blockquote data-start="32778" data-end="33027">
<p data-start="32780" data-end="33027">The authoritative evidence still exists, but the search projection becomes stale or missing. I'd expect a retry/reconciliation strategy and would specifically verify whether the implementation uses an outbox or another reliable indexing mechanism.</p>
</blockquote>
<hr data-start="33029" data-end="33032">
<p data-start="33034" data-end="33095"><strong data-start="33034" data-end="33095">Q: What happens if the Service Bus message is duplicated?</strong></p>
<blockquote data-start="33097" data-end="33260">
<p data-start="33099" data-end="33260">Consumers need idempotent processing. I would use a stable business identifier/workflow identity to prevent duplicate media processing or duplicate side effects.</p>
</blockquote>
<hr data-start="33262" data-end="33265">
<p data-start="33267" data-end="33302"><strong data-start="33267" data-end="33302">Q: Is this strongly consistent?</strong></p>
<blockquote data-start="33304" data-end="33430">
<p data-start="33306" data-end="33430">No. The architecture is intentionally eventually consistent between SQL, Elasticsearch, media processing, and notifications.</p>
</blockquote>
<hr data-start="33432" data-end="33435">
<h3 data-section-id="1vsya9c" data-start="33437" data-end="33449">Security</h3>
<p data-start="33451" data-end="33490"><strong data-start="33451" data-end="33490">Q: Where does authorization happen?</strong></p>
<blockquote data-start="33492" data-end="33661">
<p data-start="33494" data-end="33661">At the PEP/PDP boundary before the domain operation. ACP evaluates whether the authenticated user can perform the requested privilege on the specific resource/context.</p>
</blockquote>
<hr data-start="33663" data-end="33666">
<h3 data-section-id="bemb21" data-start="33668" data-end="33683">Scalability</h3>
<p data-start="33685" data-end="33718"><strong data-start="33685" data-end="33718">Q: What scales independently?</strong></p>
<blockquote data-start="33720" data-end="33884">
<p data-start="33722" data-end="33884">Case/Evidence ingestion, message processing, Durable Function orchestration, and media processing can scale independently because they communicate asynchronously.</p>
</blockquote>
<hr data-start="33886" data-end="33889">
<h3 data-section-id="l5icra" data-start="33891" data-end="33906">Reliability</h3>
<p data-start="33908" data-end="33963"><strong data-start="33908" data-end="33963">Q: How do you handle a 2-hour media processing job?</strong></p>
<blockquote data-start="33965" data-end="34138">
<p data-start="33967" data-end="34138">Don't keep an HTTP request open. Persist state, enqueue work, orchestrate it durably, checkpoint progress, retry transient failures, and publish completion asynchronously.</p>
</blockquote>
<hr data-start="34140" data-end="34143">
<h1 data-section-id="1892e0o" data-start="34145" data-end="34194">52. The one mental model I want you to remember</h1>
<p data-start="34196" data-end="34231">Don't memorize all the class names.</p>
<p data-start="34233" data-end="34247">Remember this:</p>
<pre class="overflow-visible! px-0!" data-start="34249" data-end="35606"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             WHERE DID THE FILE COME FROM?
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
        USER        REQUEST       TRIGGER
          │            │            │
          └────────────┼────────────┘
                       ▼
               CAN USER DO THIS?
                       │
                    ACP/PEP
                       │
                     ALLOW
                       │
                       ▼
               CREATE EVIDENCE
                       │
                       ▼
                 SQL = TRUTH
                       │
                       ▼
                Elasticsearch
                 = SEARCH VIEW
                       │
                       ▼
                  EVENT BUS
                       │
                       ▼
              MEDIA WORKFLOW
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
             AV      TRANS-    TRANS-
            Scan     code      CRIPT
              │        │        │
              └────────┼────────┘
                       ▼
                  CALLBACK
                       │
                       ▼
                UPDATE STATE
                       │
                ┌──────┴──────┐
                ▼             ▼
            Re-index       Notify UI</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="35608" data-end="35652">And the <strong data-start="35616" data-end="35648">Staff Engineer-level insight</strong> is:</p>
<blockquote data-start="35654" data-end="36185">
<p data-start="35656" data-end="36185"><strong data-start="35656" data-end="36185">The system deliberately separates the lifecycle of “a file has arrived” from “this file is valid processed evidence attached to a case.” SQL provides authoritative state, Elasticsearch provides a searchable projection, Service Bus provides asynchronous decoupling, and Durable Functions manage long-running media workflows. The resulting architecture is scalable and resilient, but introduces eventual consistency, distributed failure modes, idempotency requirements, and the need for strong observability and reconciliation.</strong></p>
</blockquote>
<p data-start="36187" data-end="36355" data-is-last-node="" data-is-only-node="">That's the level of explanation that moves the discussion from <strong data-start="36250" data-end="36271">“I know the code”</strong> to <strong data-start="36275" data-end="36355" data-is-last-node="">“I understand the architecture and can make engineering decisions about it.”</strong></p><!--EndFragment-->
</body>
</html>