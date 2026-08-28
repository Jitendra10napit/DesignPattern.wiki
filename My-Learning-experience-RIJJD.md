<html>
<body>
<!--StartFragment--><h3 data-section-id="rge4nu" data-start="197" data-end="243" class="PDq2pG_selectionAnchorContainer">Simple way to explain the ExacqVision flow<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h3>
<p data-start="245" data-end="282"><strong data-start="245" data-end="282">1. What is an ExacqVision export?</strong></p>
<p data-start="284" data-end="429">An ExacqVision export looks like a normal Windows <code data-start="334" data-end="340">.exe</code> file, but it is <strong data-start="357" data-end="428">not really an application containing the video inside its resources</strong>.</p>
<p data-start="431" data-end="528">The actual ExacqVision data is stored as <strong data-start="472" data-end="527">raw binary data appended at the end of the EXE file</strong>.</p>
<p data-start="530" data-end="570">So, the first thing our decoder does is:</p>
<blockquote data-start="572" data-end="684">
<p data-start="574" data-end="684">“Treat the EXE as a container, find where the PE sections end, and start reading ExacqVision data from there.”</p>
</blockquote>
<p data-start="686" data-end="711">The starting position is:</p>
<p data-start="713" data-end="810"><strong data-start="713" data-end="772">End of the last PE section = Start of ExacqVision data.</strong> <span class="contents" data-content-reference-start="773" data-content-reference-end="802"></span></p>
<hr data-start="812" data-end="815">
<h3 data-section-id="xniaa5" data-start="817" data-end="870">2. How do we know it is a valid ExacqVision file?</h3>
<p data-start="872" data-end="917">The decoder first performs some basic checks:</p>
<ul data-start="919" data-end="1059">
<li data-section-id="199kozs" data-start="919" data-end="942">
File starts with <code data-start="938" data-end="942">MZ</code>
</li>
<li data-section-id="3xzcac" data-start="943" data-end="972">
PE header contains <code data-start="964" data-end="972">PE\0\0</code>
</li>
<li data-section-id="1j2dp97" data-start="973" data-end="997">
Machine type is <code data-start="991" data-end="997">i386</code>
</li>
<li data-section-id="1yr4ysq" data-start="998" data-end="1023">
It is a PE32 executable
</li>
<li data-section-id="w4xml5" data-start="1024" data-end="1059">
It uses the Windows GUI subsystem
</li>
</ul>
<p data-start="1061" data-end="1107">These checks are basically a <strong data-start="1090" data-end="1106">quick filter</strong>.</p>
<p data-start="1109" data-end="1240">If the file doesn't pass these checks, we don't waste time trying to parse it as ExacqVision. <span class="contents" data-content-reference-start="1195" data-content-reference-end="1224"></span></p>
<p data-start="1242" data-end="1268"><strong data-start="1242" data-end="1268">You can explain it as:</strong></p>
<blockquote data-start="1270" data-end="1426">
<p data-start="1272" data-end="1426">“First, we do a cheap validation to make sure the EXE has the expected Windows PE structure. This prevents unnecessary processing of unrelated EXE files.”</p>
</blockquote>
<hr data-start="1428" data-end="1431">
<h3 data-section-id="1uf4vpg" data-start="1433" data-end="1474">3. What comes after the PE structure?</h3>
<p data-start="1476" data-end="1543">Immediately after the PE sections, we have the <strong data-start="1523" data-end="1542">ExacqDataHeader</strong>.</p>
<p data-start="1545" data-end="1617">This header contains references to different sections of the Exacq data.</p>
<p data-start="1619" data-end="1646">The important sections are:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Section | Purpose
-- | --
Section 0 | Index information
Section 1 | Camera information + actual media data
Section 2 | XML metadata

</div></div>
<p data-start="1811" data-end="1928">There are actually <strong data-start="1830" data-end="1850">10 section slots</strong>, but currently we use only these three. <span class="contents" data-content-reference-start="1875" data-content-reference-end="1904"></span></p>
<hr data-start="1930" data-end="1933">
<h3 data-section-id="10ukhkt" data-start="1935" data-end="1968">4. What is the Index section?</h3>
<p data-start="1970" data-end="2046">The Index section tells us <strong data-start="1997" data-end="2045">what frames exist and where they are located</strong>.</p>
<p data-start="2048" data-end="2060">It contains:</p>
<ul data-start="2062" data-end="2156">
<li data-section-id="1nsyrnh" data-start="2062" data-end="2095">
Information about the recording
</li>
<li data-section-id="wvcer8" data-start="2096" data-end="2116">
32 channel records
</li>
<li data-section-id="1fmcdir" data-start="2117" data-end="2156">
Frame records for all recorded frames
</li>
</ul>
<p data-start="2158" data-end="2197">Each frame record tells us things like:</p>
<ul data-start="2199" data-end="2302">
<li data-section-id="6c343c" data-start="2199" data-end="2235">
Which camera/channel it belongs to
</li>
<li data-section-id="1h2vqrq" data-start="2236" data-end="2247">
Timestamp
</li>
<li data-section-id="1menia7" data-start="2248" data-end="2276">
Where the frame is located
</li>
<li data-section-id="1dbj7u8" data-start="2277" data-end="2289">
Frame size
</li>
<li data-section-id="1dbh2vh" data-start="2290" data-end="2302">
Frame type
</li>
</ul>
<p data-start="2304" data-end="2326">An important point is:</p>
<p data-start="2328" data-end="2356"><strong data-start="2328" data-end="2356">TypeID <code data-start="2337" data-end="2341">28</code> means audio.</strong></p>
<p data-start="2358" data-end="2393">Other TypeIDs are treated as video.</p>
<p data-start="2395" data-end="2526">This TypeID is more reliable than trying to identify audio only from MPEG stream information. <span class="contents" data-content-reference-start="2465" data-content-reference-end="2494"></span></p>
<hr data-start="2528" data-end="2531">
<h3 data-section-id="1j8pnob" data-start="2533" data-end="2573">5. What is the Cam58 + Data section?</h3>
<p data-start="2575" data-end="2637">This is where we get the <strong data-start="2600" data-end="2636">camera/media-related information</strong>.</p>
<p data-start="2639" data-end="2651">It contains:</p>
<ol data-start="2653" data-end="2762">
<li data-section-id="13w4o9a" data-start="2653" data-end="2684">
A fixed camera metadata area
</li>
<li data-section-id="sa3gik" data-start="2685" data-end="2700">
Some padding
</li>
<li data-section-id="3n9mn4" data-start="2701" data-end="2726">
An MPEG Program Stream
</li>
<li data-section-id="z9ss6t" data-start="2727" data-end="2762">
A Program Stream Map, or <strong data-start="2755" data-end="2762">PSM</strong>
</li>
</ol>
<p data-start="2764" data-end="2842">The PSM contains information about the streams, including the <strong data-start="2826" data-end="2841">camera name</strong>.</p>
<p data-start="2844" data-end="2895">The camera name is stored as a 32-byte ASCII field.</p>
<p data-start="2897" data-end="2941">We use that information to create a mapping:</p>
<blockquote data-start="2943" data-end="2973">
<p data-start="2945" data-end="2973"><strong data-start="2945" data-end="2973">Channel ID → Camera Name</strong></p>
</blockquote>
<p data-start="2975" data-end="2987">For example:</p>
<pre class="overflow-visible! px-0!" data-start="2989" data-end="3069"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Channel 0 → Front Door
Channel 1 → Parking Lot
Channel 2 → Reception</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3071" data-end="3186">This mapping is later used to name the extracted files and populate metadata. <span class="contents" data-content-reference-start="3117" data-content-reference-end="3146"></span></p>
<hr data-start="3188" data-end="3191">
<h3 data-section-id="1silofy" data-start="3193" data-end="3238">6. How are video and audio frames stored?</h3>
<p data-start="3240" data-end="3323">An important point is that frames are <strong data-start="3278" data-end="3322">not stored camera-by-camera sequentially</strong>.</p>
<p data-start="3325" data-end="3350">They are <strong data-start="3334" data-end="3349">interleaved</strong>.</p>
<p data-start="3352" data-end="3364">For example:</p>
<pre class="overflow-visible! px-0!" data-start="3366" data-end="3471"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Camera 1 Video
Camera 2 Video
Camera 1 Audio
Camera 3 Video
Camera 2 Audio
Camera 1 Video
...</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3473" data-end="3556">Each frame has a <strong data-start="3490" data-end="3517">32-byte internal header</strong>, followed by the actual media payload.</p>
<p data-start="3558" data-end="3582">The payload can contain:</p>
<ul data-start="3584" data-end="3684">
<li data-section-id="16pyagu" data-start="3584" data-end="3591">
H.264
</li>
<li data-section-id="16pyagv" data-start="3592" data-end="3599">
H.265
</li>
<li data-section-id="1kxavkh" data-start="3600" data-end="3619">
PCM / G.711 audio
</li>
<li data-section-id="65v3ke" data-start="3620" data-end="3684">
Some MP2 audio, although MP2 is not supported by this decoder.
</li>
</ul>
<p data-start="3686" data-end="3825">Frames that contain only the 32-byte header and no actual payload are considered invalid and skipped. <span class="contents" data-content-reference-start="3748" data-content-reference-end="3778"></span></p>
<hr data-start="3827" data-end="3830">
<h2 data-section-id="1jynu6t" data-start="3832" data-end="3876">7. How does the conversion actually work?</h2>
<p data-start="3878" data-end="3944">The complete conversion can be explained in <strong data-start="3922" data-end="3943">four major stages</strong>:</p>
<pre class="overflow-visible! px-0!" data-start="3946" data-end="4056"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>EXACQ .EXE
    ↓
A. Sniff / Identify
    ↓
B. Probe / Extract
    ↓
C. Convert
    ↓
D. MP4 Output</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1m4jlkm" data-start="4058" data-end="4081">A. Sniff / Identify</h3>
<p data-start="4083" data-end="4109">The manifest tells VINNIE:</p>
<blockquote data-start="4111" data-end="4169">
<p data-start="4113" data-end="4169">“For <code data-start="4118" data-end="4124">.exe</code> files, ExacqVision is one possible decoder.”</p>
</blockquote>
<p data-start="4171" data-end="4220">But the <code data-start="4179" data-end="4185">.exe</code> extension alone is <strong data-start="4205" data-end="4219">not enough</strong>.</p>
<p data-start="4222" data-end="4293">The decoder must successfully parse the internal ExacqVision structure.</p>
<p data-start="4295" data-end="4340">If parsing fails, it returns <code data-start="4324" data-end="4330">null</code>, meaning:</p>
<blockquote data-start="4342" data-end="4396">
<p data-start="4344" data-end="4396">“This is not an ExacqVision file that I can handle.”</p>
</blockquote>
<p data-start="4398" data-end="4474">Then another decoder can try the file. <span class="contents" data-content-reference-start="4390" data-content-reference-end="4421"></span></p>
<hr data-start="4476" data-end="4479">
<h3 data-section-id="kskzk2" data-start="4481" data-end="4503">B. Probe / Extract</h3>
<p data-start="4505" data-end="4566">Once the file is accepted, we extract the useful information.</p>
<p data-start="4568" data-end="4580">The decoder:</p>
<ol data-start="4582" data-end="4837">
<li data-section-id="100n9rw" data-start="4582" data-end="4613">
Parses the EXE/PE structure.
</li>
<li data-section-id="varmim" data-start="4614" data-end="4640">
Reads the Exacq header.
</li>
<li data-section-id="378b3k" data-start="4641" data-end="4660">
Reads the index.
</li>
<li data-section-id="148ay4l" data-start="4661" data-end="4689">
Reads camera information.
</li>
<li data-section-id="fm57q7" data-start="4690" data-end="4723">
Reads the MPEG Program Stream.
</li>
<li data-section-id="1h2nrb9" data-start="4724" data-end="4741">
Reads the PSM.
</li>
<li data-section-id="1apx4ig" data-start="4742" data-end="4767">
Resolves camera names.
</li>
<li data-section-id="ink1e0" data-start="4768" data-end="4790">
Reads XML metadata.
</li>
<li data-section-id="halkxw" data-start="4791" data-end="4837">
Separates the interleaved frames by camera.
</li>
</ol>
<p data-start="4839" data-end="4890">The important operation here is <strong data-start="4871" data-end="4889">demultiplexing</strong>.</p>
<p data-start="4892" data-end="4908">In simple terms:</p>
<blockquote data-start="4910" data-end="5065">
<p data-start="4912" data-end="5065">“The original file contains frames from multiple cameras mixed together. We separate those frames and create an individual media stream for each camera.”</p>
</blockquote>
<p data-start="5067" data-end="5079">For example:</p>
<pre class="overflow-visible! px-0!" data-start="5081" data-end="5240"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Exacq EXE
    │
    ├── Camera 1 → Camera1.ps / Camera1.wav
    ├── Camera 2 → Camera2.ps / Camera2.wav
    └── Camera 3 → Camera3.ps / Camera3.wav</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5242" data-end="5279"><span class="contents" data-content-reference-start="5189" data-content-reference-end="5220"></span></p>
<hr data-start="5281" data-end="5284">
<h3 data-section-id="6x1j72" data-start="5286" data-end="5307">C. Convert to MP4</h3>
<p data-start="5309" data-end="5355">Now we have individual <code data-start="5332" data-end="5337">.ps</code> and <code data-start="5342" data-end="5348">.wav</code> files.</p>
<p data-start="5357" data-end="5411">The decoder checks what the requested output requires.</p>
<p data-start="5413" data-end="5439">The important decision is:</p>
<p data-start="5441" data-end="5486"><strong data-start="5441" data-end="5486">Can we remux, or do we need to transcode?</strong></p>
<h4 data-start="5488" data-end="5498">Remux</h4>
<p data-start="5500" data-end="5568">If the video is already H.264 or H.265 and is suitable for remuxing:</p>
<pre class="overflow-visible! px-0!" data-start="5570" data-end="5590"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>PS → MP4</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5592" data-end="5626">We <strong data-start="5595" data-end="5625">do not re-encode the video</strong>.</p>
<p data-start="5628" data-end="5659">We simply change the container.</p>
<p data-start="5661" data-end="5669">This is:</p>
<ul data-start="5671" data-end="5711">
<li data-section-id="1y9hd3z" data-start="5671" data-end="5679">
Faster
</li>
<li data-section-id="di0cg2" data-start="5680" data-end="5690">
Lossless
</li>
<li data-section-id="1ty9nkm" data-start="5691" data-end="5711">
Less CPU intensive
</li>
</ul>
<p data-start="5713" data-end="5748">The configuration essentially says:</p>
<blockquote data-start="5750" data-end="5783">
<p data-start="5752" data-end="5783"><code data-start="5752" data-end="5783">OutputVideoCodecName = "copy"</code></p>
</blockquote>
<p data-start="5785" data-end="5822"><span class="contents" data-content-reference-start="5726" data-content-reference-end="5757"></span></p>
<h4 data-start="5824" data-end="5838">Transcode</h4>
<p data-start="5840" data-end="5920">If the video cannot be directly remuxed, or transcoding is explicitly requested:</p>
<pre class="overflow-visible! px-0!" data-start="5922" data-end="5963"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>PS → FFmpeg → H.264/AAC → MP4</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5965" data-end="6057">Here FFmpeg actually decodes and re-encodes the media. <span class="contents" data-content-reference-start="5955" data-content-reference-end="5986"></span></p>
<hr data-start="6059" data-end="6062">
<h2 data-section-id="1id27f5" data-start="6064" data-end="6097">8. What happens to timestamps?</h2>
<p data-start="6099" data-end="6216">One important architectural limitation is that Exacq does <strong data-start="6157" data-end="6215">not reliably provide frame-level wall-clock timestamps</strong>.</p>
<p data-start="6218" data-end="6299">Instead, the decoder calculates an <strong data-start="6253" data-end="6298">elapsed/relative timestamp for each frame</strong>.</p>
<p data-start="6301" data-end="6313">For example:</p>
<pre class="overflow-visible! px-0!" data-start="6315" data-end="6400"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Camera 1

Frame 1 → 0 ms
Frame 2 → 33 ms
Frame 3 → 66 ms
Frame 4 → 100 ms</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6402" data-end="6506">The decoder also ensures timestamps keep increasing, with at least a <strong data-start="6471" data-end="6490">1 ms difference</strong> when necessary.</p>
<p data-start="6508" data-end="6542">That's why the decoder advertises:</p>
<blockquote data-start="6544" data-end="6566">
<p data-start="6546" data-end="6566"><strong data-start="6546" data-end="6566">Time_ElapsedOnly</strong></p>
</blockquote>
<p data-start="6568" data-end="6776">The overall recording's start/end date and time are available from the IndexHeader, but not reliably for every individual frame. <span class="contents" data-content-reference-start="6626" data-content-reference-end="6657"></span> <span class="contents" data-content-reference-start="6658" data-content-reference-end="6689"></span></p>
<hr data-start="6778" data-end="6781">
<h2 data-section-id="qlg7fl" data-start="6783" data-end="6809">9. What about timezone?</h2>
<p data-start="6811" data-end="6828">The XML contains:</p>
<ul data-start="6830" data-end="6860">
<li data-section-id="1pdcx8b" data-start="6830" data-end="6842">
GMT offset
</li>
<li data-section-id="t1kqef" data-start="6843" data-end="6860">
DST information
</li>
</ul>
<p data-start="6862" data-end="6916">But it does <strong data-start="6874" data-end="6906">not contain a named timezone</strong>, such as:</p>
<pre class="overflow-visible! px-0!" data-start="6918" data-end="6973"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Asia/Kolkata
America/New_York
Europe/London</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6975" data-end="7135">Therefore, the decoder stores the numeric offset and DST information rather than trying to invent a Windows timezone ID. <span class="contents" data-content-reference-start="7009" data-content-reference-end="7040"></span></p>
<hr data-start="7137" data-end="7140">
<h1 data-section-id="44rupv" data-start="7142" data-end="7185">The whole architecture in one explanation</h1>
<p data-start="7187" data-end="7294">If you need to explain this in an interview, design discussion, or knowledge-transfer session, I would say:</p>
<blockquote data-start="7296" data-end="8430">
<p data-start="7298" data-end="7463"><strong data-start="7298" data-end="7463">“ExacqVision exports its recording as a Windows EXE, but the EXE is basically a wrapper. The actual Exacq proprietary data is appended after the last PE section.</strong></p>
<p data-start="7468" data-end="7661"><strong data-start="7468" data-end="7661">Our decoder first validates the PE structure and locates the beginning of the Exacq data. It then parses the Exacq header, index, camera metadata, MPEG Program Stream Map, and XML metadata.</strong></p>
<p data-start="7666" data-end="7877"><strong data-start="7666" data-end="7877">The recording contains frames from multiple cameras interleaved together, so we use the frame index to identify the channel and separate the frames into individual per-camera program streams and audio files.</strong></p>
<p data-start="7882" data-end="8127"><strong data-start="7882" data-end="8127">After extraction, we use FFprobe to understand the streams. During conversion, if the video is already H.264 or H.265 and suitable for remuxing, we simply copy the video stream into an MP4 container. Otherwise, we use FFmpeg to transcode it.</strong></p>
<p data-start="8132" data-end="8430"><strong data-start="8132" data-end="8390">The final output is a standard MP4 per requested camera, with elapsed timing and available metadata. The decoder is also designed defensively—if any structural parsing fails, it returns null instead of crashing, allowing another decoder to try the file.”</strong> <span class="contents" data-content-reference-start="8296" data-content-reference-end="8327"></span></p>
</blockquote>
<h3 data-section-id="9amkxt" data-start="8432" data-end="8468">The key architecture to remember</h3>
<pre class="overflow-visible! px-0!" data-start="8470" data-end="9626"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>             ExacqVision .EXE
                    │
                    ▼
          ┌──────────────────┐
          │ PE/EXE Validation│
          └────────┬─────────┘
                   │
                   ▼
          Find Exacq Data Start
                   │
                   ▼
          ┌──────────────────┐
          │ ExacqDataHeader  │
          └────────┬─────────┘
                   │
          ┌────────┼─────────┐
          ▼        ▼         ▼
       Index     Cam/Data    XML
          │        │         │
          └────────┼─────────┘
                   ▼
          Frame + Camera Mapping
                   │
                   ▼
             Demultiplex
                   │
          ┌────────┴────────┐
          ▼                 ▼
      Camera.ps         Camera.wav
          │                 │
          └────────┬────────┘
                   ▼
               FFmpeg
                   │
            ┌──────┴──────┐
            ▼             ▼
          Remux         Transcode
          H.264/H.265   → H.264/AAC
            │             │
            └──────┬──────┘
                   ▼
              Standard MP4</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9628" data-end="9742" data-is-last-node="" data-is-only-node=""><strong data-start="9628" data-end="9644">In one line:</strong><br data-start="9644" data-end="9647">
<strong data-start="9647" data-end="9742" data-is-last-node="">EXE → Parse proprietary data → Separate cameras → Probe streams → Remux or transcode → MP4.</strong></p><!--EndFragment-->
</body>
</html>