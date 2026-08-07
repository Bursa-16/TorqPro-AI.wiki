<html>
<body>
<!--StartFragment--><hr data-start="62" data-end="65">
<h1 data-section-id="1gx3g4i" data-start="67" data-end="115" class="">TorqPro v2.9.4 – Question Lifecycle Management</h1>
<h2 data-section-id="3mxyyo" data-start="117" data-end="135">Release Summary</h2>
<p data-start="137" data-end="248">Phase 2.9.4 introduces a complete question lifecycle management framework for the TorqPro Question Bank module.</p>
<p data-start="250" data-end="460">The existing immutable JSON architecture was preserved while lifecycle management, audit tracking, retrieval filtering, authorization support, and backward-compatible database migration capabilities were added.</p>
<hr data-start="462" data-end="465">
<h2 data-section-id="pysz2t" data-start="467" data-end="487">Main Improvements</h2>
<h3 data-section-id="1acutcz" data-start="489" data-end="513">Lifecycle management</h3>
<ul data-start="515" data-end="688">
<li data-section-id="1su3mf1" data-start="515" data-end="536">
Soft-delete support
</li>
<li data-section-id="1spq8q7" data-start="537" data-end="554">
Restore support
</li>
<li data-section-id="1aq3pc5" data-start="555" data-end="572">
Archive support
</li>
<li data-section-id="1gqueu6" data-start="573" data-end="604">
Lifecycle audit trail support
</li>
<li data-section-id="13hraw8" data-start="605" data-end="648">
Transaction-safe multi-version operations
</li>
<li data-section-id="1lrgv57" data-start="649" data-end="688">
Backward-compatible migration support
</li>
</ul>
<hr data-start="690" data-end="693">
<h3 data-section-id="1wf8f4r" data-start="695" data-end="721">Retrieval improvements</h3>
<ul data-start="723" data-end="854">
<li data-section-id="1pwywja" data-start="723" data-end="742">
<code data-start="725" data-end="742">include_deleted</code>
</li>
<li data-section-id="10wr4od" data-start="743" data-end="763">
<code data-start="745" data-end="763">include_archived</code>
</li>
<li data-section-id="13p91qr" data-start="764" data-end="798">
Improved default filtering logic
</li>
<li data-section-id="1xcfp23" data-start="799" data-end="854">
Preservation of existing <code data-start="826" data-end="844">publishable_only</code> behaviour
</li>
</ul>
<hr data-start="856" data-end="859">
<h3 data-section-id="luh3zi" data-start="861" data-end="878">API endpoints</h3>
<pre class="overflow-visible! px-0!" data-start="880" data-end="1000"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>POST   /api/question-bank/&lt;id&gt;/archive
POST   /api/question-bank/&lt;id&gt;/restore
DELETE /api/question-bank/&lt;id&gt;</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="1002" data-end="1005">
<h3 data-section-id="1uy85y5" data-start="1007" data-end="1024">Authorization</h3>
<p data-start="1026" data-end="1077">The existing authorization framework was preserved.</p>
<p data-start="1079" data-end="1177">New lifecycle actions were integrated into the existing callback-based authorization architecture.</p>
<pre class="overflow-visible! px-0!" data-start="1179" data-end="1218"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>soft_delete
restore
archive</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1220" data-end="1270">No route-level authorization logic was introduced.</p>
<hr data-start="1272" data-end="1275">
<h2 data-section-id="1mw7t11" data-start="1277" data-end="1296">Database Changes</h2>
<h3 data-section-id="ip9pr7" data-start="1298" data-end="1315">Added columns</h3>
<pre class="overflow-visible! px-0!" data-start="1317" data-end="1387"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>is_deleted
archived_at
archived_by
modified_at
modified_by</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="ylt40o" data-start="1389" data-end="1404">Added table</h3>
<pre class="overflow-visible! px-0!" data-start="1406" data-end="1447"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>question_bank_lifecycle_audit</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="1449" data-end="1452">
<h2 data-section-id="hahh78" data-start="1454" data-end="1475">Validation Results</h2>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Item | Result
-- | --
Full regression suite | 2714 passed
New tests | 54
Failed tests | 0
Bundle verification | Passed
Patch verification | Passed
Clean clone verification | Passed

</div></div>
<hr data-start="1698" data-end="1701">
<h2 data-section-id="u0dult" data-start="1703" data-end="1720">Modified Files</h2>
<pre class="overflow-visible! px-0!" data-start="1722" data-end="2040"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>backend/question_bank/store.py
backend/question_bank/errors.py
backend/question_bank/transitions.py
backend/question_bank/service.py
backend/question_bank/retrieval.py
backend/api/routes/question_bank.py
tests/test_faz_2_9_1_question_bank_foundation.py
tests/test_faz_2_9_4_question_lifecycle_management.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="2042" data-end="2045">
<h2 data-section-id="1trnblk" data-start="2047" data-end="2068">Commit Information</h2>
<pre class="overflow-visible! px-0!" data-start="2070" data-end="2176"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Commit: d5d63b8db2bf40194724d7504f772196e0fa99a4
Release: v2.9.4
Status: Latest stable release</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="2178" data-end="2181">
<h2 data-section-id="14f6my7" data-start="2183" data-end="2200">Release Assets</h2>
<pre class="overflow-visible! px-0!" data-start="2202" data-end="2323"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>faz-2.9.4-question-lifecycle-management.bundle
faz-2.9.4-question-lifecycle-management.patch
SHA256SUMS_7.txt</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="2325" data-end="2328">
<h2 data-section-id="wy9z2l" data-start="2330" data-end="2343">Next Phase</h2>
<pre class="overflow-visible! px-0!" data-start="2345" data-end="2441"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Phase 2.9.5
Question categorization
Tagging
Advanced filtering
Search infrastructure</span></code></pre></div></div></div></div></div></div></div></div></div></div></div></div></div></pre><!--EndFragment-->
</body>
</html>