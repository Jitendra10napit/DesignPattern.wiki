<html><head></head><body><p>Here's the whole process as you'd explain it as a Solution Architect: the idea first, then how it works inside, then code, performance and the cross-questions. As before, it's a sound design that matches what your wiki and resume say (SHA-256 at upload, indexed, checked before processing, about 20% saving), not NICE's actual source code.</p>
<h2>1. The problem and the idea (say this first)</h2>
<blockquote>
<p>"Investigators often upload the <strong>same CCTV clip into several cases</strong>. Each copy was stored again and went through virus scanning, transcoding and thumbnails again, which is the most expensive part of our platform. We wanted to recognise identical content and process it <strong>only once</strong>."</p>
</blockquote>
<p><strong>The idea:</strong> give every file a <strong>fingerprint</strong> based on its content. Same content gives the same fingerprint, which means a duplicate, which means reuse instead of reprocessing.</p>
<h2>2. How a 1 KB or 50 GB file becomes exactly 32 bytes</h2>
<p>This is the question that trips people up, so understand it properly.</p>
<p><strong>SHA-256 doesn't compress the file. It <em>summarises</em> it into a fixed-size fingerprint.</strong></p>
<p>How it works inside, in simple words:</p>
<ol>
<li>SHA-256 keeps a small <strong>state</strong> of <strong>8 numbers × 4 bytes = 32 bytes</strong>, which starts with fixed values.</li>
<li>It reads the file in <strong>64-byte blocks</strong>.</li>
<li>For each block, it <strong>mixes</strong> the block into the 32-byte state using bit operations (rotations, additions, XOR). The state changes completely after every block.</li>
<li>At the end it adds padding plus the <strong>file's length</strong>, mixes that in too, and <strong>the final 32-byte state <em>is</em> the hash</strong>.</li>
</ol>
<pre><code>state(32 B) ──mix(block 1)──► state ──mix(block 2)──► state ── ... ──mix(last block + length)──► HASH (32 B)
</code></pre>
<ul>
<li>For a 1 KB file, that's about 16 mixing rounds. For 50 GB, about 800 million. <strong>The state is always 32 bytes</strong>, so the output is always 32 bytes.</li>
<li><strong>Analogy:</strong> a running total on a till. Whether you scan 3 items or 3 million, the display is one number. SHA-256 is a running total that's <em>extremely sensitive</em>: change any byte anywhere and the final number is completely different.</li>
</ul>
<p><strong>"How can 32 bytes be unique for every possible file?"</strong></p>
<ul>
<li>Strictly, they can't. There are infinitely many files and only 2²⁵⁶ possible hashes, so collisions must <em>exist</em> (the pigeonhole principle).</li>
<li>But 2²⁵⁶ is roughly 10⁷⁷, comparable to the number of atoms in the observable universe. Nobody has ever found a SHA-256 collision, so in practice <strong>same hash means same content</strong>.</li>
<li>We also store the <strong>file size</strong> and match on hash + size, which costs nothing extra.</li>
</ul>
<h2>3. The end-to-end flow</h2>
<pre><code>1. Browser       → starts upload session (FileUploadService)          metadata in Table Storage
2. Browser       → sends 8 MB chunks (parallel, resumable)            each chunk staged as a block in Blob
3. FUS           → all chunks arrived → commit block list             the blob is now one file (temp path)
4. Background Fn → stream the committed blob once → SHA-256           32-byte ContentHash + size
5. Dedup service → index lookup (hash + size) in the agency's DB
      ├─ found     → new Evidence row → existing StoredFile           delete temp blob, SKIP media pipeline
      └─ not found → StoredFile + Evidence → move blob → ProcessMediaFile → scan / transcode / thumbnail
6. User sees evidence "Ready" (duplicate: instantly; new: after processing)
</code></pre>
<h2>4. 1 KB vs 50 GB: what changes and what doesn't</h2>

  | 1 KB file | 50 GB file
-- | -- | --
Upload method | One request | Chunked: 8 MB × 6,400 chunks, parallel and resumable
Server memory | ~80 KB buffer | The same ~80 KB buffer (streaming)
Hash computation | Microseconds | Minutes. Every byte must be read, and reading is the slow part, not the maths
Where hashing runs | Inline | Background Function, so the user isn't waiting
ContentHash in SQL | 32 bytes | 32 bytes
SQL row | ~200 bytes | ~200 bytes
File bytes | Blob | Blob
Saving if duplicate | Tiny | Huge: 50 GB of storage plus all the processing


<p><strong>Where the real time goes for a 50 GB file:</strong> reading 50 GB from storage, not the SHA-256 maths. Modern CPUs have built-in SHA instructions and hash at roughly gigabytes per second per core, faster than storage usually delivers. So the hashing Function should run in the <strong>same Azure region</strong> as the storage account.</p>
<h2>7. Cross-questions with answers</h2>
<ol>
<li>
<p><strong>"Why SHA-256 and not MD5 or SHA-1?"</strong> MD5 and SHA-1 have known collisions: someone can <em>craft</em> two different files with the same hash. For legal evidence that's unacceptable. SHA-256 has no known collisions and is fast enough.</p>
</li>
<li>
<p><strong>"Why not hash in the browser and skip the upload entirely?"</strong> You can, as an optimisation, because it saves bandwidth. But <strong>never trust a client hash</strong>: someone could claim the hash of evidence they don't have and get linked to it. The server always calculates or verifies the hash itself.</p>
</li>
<li>
<p><strong>"Can't you hash each chunk as it arrives?"</strong> Chunks arrive in parallel on different servers, and SHA-256 needs the bytes <strong>in order</strong>. Hashing the list of chunk hashes works, but that's not the standard file hash, and it only matches if every upload uses the same chunk size. So we hash once after commit.</p>
</li>
<li>
<p><strong>"Two people upload the same file at the same second?"</strong> Both look up the hash and find nothing, and both try to insert. The <strong>unique index</strong> lets only one succeed. The other catches the error, re-reads the winner and links to it.</p>
</li>
<li>
<p><strong>"A video is re-encoded or trimmed. Is it detected?"</strong> No. SHA-256 is an <strong>exact byte match</strong>. Detecting similar videos would need <strong>perceptual hashing</strong>, which is a different, fuzzier problem and wasn't our goal.</p>
</li>
<li>
<p><strong>"Different file name, same content?"</strong> Detected. Only the content is hashed; each evidence row keeps its own name.</p>
</li>
<li>
<p><strong>"Does de-duplication break chain of custody?"</strong> No. Each <code>Evidence</code> row keeps its own uploader, time, case and audit trail. <strong>Only the bytes are shared.</strong> The hash actually <em>helps</em> custody, because it proves the content hasn't changed.</p>
</li>
<li>
<p><strong>"Across agencies?"</strong> No, by design. Each agency has its own database, so de-duplication is per agency, for isolation and legal reasons.</p>
</li>
<li>
<p><strong>"What if the original was quarantined as a virus?"</strong> The duplicate links to a <code>StoredFile</code> with <code>MediaState = Quarantined</code>, so it's blocked immediately without scanning again.</p>
</li>
<li>
<p><strong>"Retention deletes one case's evidence. Is the shared file deleted?"</strong> Only when it's the <strong>last reference</strong>. Delete the <code>Evidence</code> row, then delete the blob and <code>StoredFile</code> only if no other evidence points to that file.</p>
</li>
<li>
<p><strong>"Hashing fails halfway through a 50 GB file?"</strong> The Service Bus message retries, the function restarts the hash from the beginning, and the operation is <strong>idempotent</strong>. Too many failures send the message to the dead-letter queue and raise an alert.</p>
</li>
<li>
<p><strong>"An abandoned upload: half the chunks sent?"</strong> Uncommitted blocks are removed by Azure Storage automatically after 7 days, and the FUS <strong>Cleanup Function</strong> removes old upload sessions.</p>
</li>
<li>
<p><strong>"How much SQL space for 10 million files?"</strong> About 200 bytes per row, so roughly 2 GB, plus about 400 MB of index. That's nothing for SQL Server, because the files themselves are in Blob.</p>
</li>
<li>
<p><strong>"How did you measure the 20%?"</strong> <em>(have your real answer ready)</em> For example: compare the number of uploads with the number of new <code>StoredFile</code> rows, plus storage size and media-job counts before and after, over the same period.</p>
</li>
<li>
<p><strong>"Why not use the hash as the primary key?"</strong> You could, but a <code>Guid</code> Id keeps foreign keys small and stable, and the unique index on the hash already gives fast lookup and prevents duplicates.</p>
</li>
</ol>
<h2>8. The 60-second SA answer</h2>
<blockquote>
<p>"Investigators often uploaded the same CCTV footage into several cases, and each copy was stored and processed again: scanning and transcoding, our most expensive steps. I designed content-based de-duplication. Files upload in 8 MB chunks to Blob through our FileUploadService. Once committed, a background Function streams the blob once and calculates its SHA-256. That gives a fixed 32-byte fingerprint whether the file is 1 KB or 50 GB, because SHA-256 mixes the content block by block into a 32-byte state. Memory stays constant because everything is streamed. In SQL we separate the physical file from the evidence record: a StoredFile row holds the hash as binary(32) with the size, under a unique index, and many Evidence rows can point to it, each keeping its own uploader and case for chain of custody. On a match we link to the existing file, delete the temporary upload and skip the whole media pipeline. The unique index handles concurrent uploads, and retention deletes the bytes only when the last reference is gone. That cut duplicate storage and processing by about 20%."</p>
</blockquote>
<p>I can add this as a section in your <code>investigate-patterns-code.md</code> file, or quiz you on these 15 cross-questions.</p></body></html>



<html><head></head><body><p>It's <strong>32 bytes</strong>, which equals <strong>256 bits</strong>. That's where the name SHA-<strong>256</strong> comes from.</p>
<pre><code>1 byte   = 8 bits
32 bytes × 8 = 256 bits   → SHA-256
</code></pre>
<p>In the code and the database:</p>
<pre><code class="language-csharp">public byte[] ContentHash { get; set; } = default!;   // array of 32 bytes  (hash.Length == 32)
</code></pre>
<pre><code class="language-sql">ContentHash binary(32)   -- SQL Server binary(n): n is in BYTES → 32 bytes
</code></pre>
<ul>
<li><code>byte[]</code> is an array of bytes, and SHA-256 always returns <strong>32 elements</strong>.</li>
<li>In SQL Server, <code>binary(n)</code> counts <strong>bytes</strong>, so <code>binary(32)</code> stores exactly 32 bytes.</li>
<li>As hex text it's <strong>64 characters</strong>, because each byte is written as 2 hex characters.</li>
</ul>

Form | Size
-- | --
Bits | 256
Bytes (byte[], binary(32)) | 32
Hex string | 64 characters


<p><strong>Memory tip:</strong> SHA-<strong>256</strong> is named after its <strong>bits</strong>; the database stores its <strong>bytes</strong> (256 ÷ 8 = 32).</p></body></html>


<html><head></head><body><p>It works fine. <strong><code>BufferSize</code> is the <em>maximum</em> the stream fetches from Blob in one request, not a fixed amount it must fill.</strong> If the file is smaller, it just reads what's there.</p>
<h2>What happens with a 1 MB file</h2>
<pre><code>File size: 1 MB, BufferSize: 4 MB

Read request 1 → Blob returns 1 MB (everything there is)
Read request 2 → 0 bytes = end of stream
SHA256.HashDataAsync sees end of stream → finishes → 32-byte hash
</code></pre>

File size | Requests to Blob (4 MB buffer) | Hash
-- | -- | --
1 KB | 1 request (1 KB) | 32 bytes
1 MB | 1 request (1 MB) | 32 bytes
4 MB | 1 request (4 MB) | 32 bytes
10 MB | 3 requests (4 + 4 + 2 MB) | 32 bytes
50 GB | ~12,800 requests | 32 bytes


<p><code>SHA256.HashDataAsync(stream)</code> doesn't care about the size. It keeps reading <strong>until the stream returns 0 bytes</strong> (end of file), so a small file just means it finishes sooner. The hash is identical to hashing the same bytes any other way.</p>
<h2>The memory nuance (good to mention)</h2>
<p>Depending on the SDK version, the read stream can set aside its buffer up front. A 4 MB buffer for a 1 KB file wastes memory, and a 4 MB array also lands on the <strong>Large Object Heap</strong> (anything of 85,000 bytes or more). We already know the size from <code>GetPropertiesAsync</code>, so size the buffer to the file:</p>
<pre><code class="language-csharp">long size = (await blob.GetPropertiesAsync(cancellationToken: ct)).Value.ContentLength;

int bufferSize = (int)Math.Min(size, 4 * 1024 * 1024);   // small file → small buffer, big file → 4 MB
bufferSize = Math.Max(bufferSize, 1);                     // guard against empty (0-byte) files

await using var stream = await blob.OpenReadAsync(
    new BlobOpenReadOptions(allowModifications: false) { BufferSize = bufferSize }, ct);

byte[] hash = await SHA256.HashDataAsync(stream, ct);    // always 32 bytes
</code></pre>
<p>You could also take a shortcut for very small files (say under 1 MB): download in one call and hash the bytes, since there's no point setting up a stream for tiny data.</p>
<pre><code class="language-csharp">if (size &lt;= 1 * 1024 * 1024)
{
    BinaryData data = (await blob.DownloadContentAsync(ct)).Value.Content;   // small → fine in memory
    hash = SHA256.HashData(data.ToMemory().Span);
}
</code></pre>
<h2>Why 4 MB for large files at all?</h2>
<ul>
<li><strong>Fewer network round-trips.</strong> 50 GB at 4 MB per request is about 12,800 requests. At 80 KB per request it would be about 650,000, which is far slower.</li>
<li><strong>Memory is still constant.</strong> One buffer per file being hashed, whether the file is 10 MB or 50 GB.</li>
<li>It's a trade-off: a <strong>bigger buffer means fewer round-trips but more memory per concurrent hash</strong>. With <code>maxConcurrentCalls = 8</code>, that's about 32 MB per instance, which is fine.</li>
</ul>
<h2>Interview line</h2>
<blockquote>
<p>"BufferSize is only the maximum chunk fetched per request. A 1 KB file is read in one request, and the hash function reads until end of stream, so it gives the same 32-byte hash for any size. Because we already know the size from the blob properties, we size the buffer to the file, so small files don't reserve 4 MB, and very small files we download and hash in one call. For large files, 4 MB chunks keep network round-trips low while memory stays constant."</p>
</blockquote></body></html>