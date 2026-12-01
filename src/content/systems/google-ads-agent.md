---
name: Agent-run Google Ads
context: production
status: live
year: December 2026
tier: featured
summary: Google Ads automation with Cursor, for a B2B hospitality Search campaign.
seoTitle: "Google Ads Automation with Cursor and MCP | Olga Neroda"
seoDescription: "How Cursor connected to Google Ads to build, audit and optimize a B2B hospitality Search campaign, from keywords and negatives to tracking fixes."
outcome: From API access and campaign build to day-one audit and live fixes.
stack: [Cursor, Google Ads, Semrush, HubSpot, Google Tag Manager]
categories: [Marketing, AI]
flow:
  - Connect Cursor to Google Ads
  - Brief in the Second Brain
  - Build Search campaign
  - Soft launch
  - Audit and fix from the API
topics:
  - Google Ads automation
  - Google Ads API
  - AI agents for paid media
  - B2B search advertising
  - Negative keyword strategy
  - Conversion tracking
  - Marketing measurement
  - Closed-loop marketing
feedback: false
order: 12
lede:
  - "I connected Cursor to Google Ads and used it to build, launch and harden a B2B hospitality Search campaign. Keyword research, campaign structure, negatives, RSA copy, conversion goals and the day-one audit all ran from the editor. Spend approval and live publishes stayed with me."
  - "The campaign sits next to our [agent-run Meta work](/systems/meta-ads-agent/). Meta had already shown that cheap traffic without employer intent wastes budget. Search was the channel for hire-intent queries, with the same [Second Brain](/systems/second-brain/) campaign loop from brief to learnings."
---

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">01</span><h2>At a glance</h2></div>
<div class="body">
<dl class="facts">
<div><dt>Role</dt><dd>AI Martech Manager. I owned the Google Ads connection, the campaign build and the post-launch fixes, with Cursor doing the research, drafting and API work.</dd></div>
<div><dt>Timeframe</dt><dd>Late November into early December 2026. Connection and build on day one. Soft launch the same day. Day-two audit and improvements the next morning.</dd></div>
<div><dt>Surface</dt><dd>Cursor, connected to Google Ads through the official ads MCP server and supporting scripts. Google Ads Editor for the writes the MCP cannot make yet.</dd></div>
<div><dt>Campaign</dt><dd>A London hospitality Search campaign for premium front-of-house staffing. Search network only. Presence geo. Exact and Phrase match only at launch.</dd></div>
<div><dt>Guardrails</dt><dd>Read reports before changing anything that spends. Conflict checks before importing negatives. I approve budget and publish steps.</dd></div>
<div><dt>Recorded in</dt><dd>A campaign folder in the Second Brain: brief, audience, creative, landing page, performance and learnings, with every figure dated and cited.</dd></div>
</dl>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">02</span><h2>What was built</h2></div>
<div class="body">
<p class="big">Three pieces, in this order.</p>
<p><strong>Access.</strong> An agent in Cursor, authorized against our Google Ads MCC and the dedicated B2B account. It can list accounts, read campaigns, keywords, search terms, assets and conversion actions. Writes that the MCP does not expose yet go out as verified Google Ads Editor imports.</p>
<p><strong>Campaign.</strong> A Search-only hospitality campaign built from a Second Brain brief: ad groups by role family, Exact and Phrase keywords, shared negative lists sized against jobseeker bleed, Responsive Search Ads aligned to the Meta creative line, sitelinks into the paid landing page, and a primary callback conversion goal.</p>
<p><strong>Memory.</strong> The same campaign space as Meta. One folder, one file per stage, every change logged back into the brief.</p>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">03</span><h2>How it works</h2></div>
<div class="body">
<figure>
<p class="scroll-hint">Scroll to see the full diagram</p>
<div class="diagram pastel-c">
<svg viewBox="0 0 1000 440" role="img" aria-label="Two paths into one Google Ads account. On the control path, a marketer asks in Cursor, the agent works through the Google Ads MCP server, and skills plus spend approval act as guardrails. On the signal path, a visitor lands on the paid page, Tag Manager and HubSpot report the callback. Both meet at the B2B ad account, and the agent reads results back through the same server.">
<defs>
<marker id="ahg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--line-strong)"/>
</marker>
</defs>
<rect class="box" x="60" y="8" width="420" height="76" rx="2"/>
<rect class="pill" x="84" y="32" width="28" height="28" rx="2"/>
<image class="logo-mono" href="/logos/cursor.svg" x="88" y="36" width="20" height="20"><title>Cursor</title></image>
<text class="t-tiny" x="128" y="32">Control</text>
<text class="t-title" x="128" y="54">A marketer asks in Cursor</text>
<text class="t-sub" x="128" y="72">Briefs, audits and changes in plain English.</text>
<rect class="box" x="520" y="8" width="420" height="76" rx="2"/>
<text class="t-tiny" x="544" y="32">Signal</text>
<text class="t-title" x="544" y="54">A visitor lands on the page</text>
<text class="t-sub" x="544" y="72">Consent first, then tags and the form load.</text>
<path class="flow" d="M270,84 L270,114" marker-end="url(#ahg)"/>
<path class="flow" d="M730,84 L730,114" marker-end="url(#ahg)"/>
<rect class="box" x="60" y="116" width="420" height="76" rx="2"/>
<rect class="pill" x="84" y="140" width="28" height="28" rx="2"/>
<image href="/logos/google.svg" x="88" y="144" width="20" height="20"><title>Google Ads</title></image>
<text class="t-tiny" x="128" y="140">Agent access</text>
<text class="t-title" x="128" y="162">Google Ads MCP server</text>
<text class="t-sub" x="128" y="180">Authorized through our own Cloud project.</text>
<rect class="box" x="520" y="116" width="420" height="76" rx="2"/>
<rect class="pill" x="544" y="140" width="28" height="28" rx="2"/>
<image href="/logos/googletagmanager.svg" x="548" y="144" width="20" height="20"><title>Google Tag Manager</title></image>
<text class="t-tiny" x="588" y="140">Tags</text>
<text class="t-title" x="588" y="162">Tag Manager fires the Ads tag</text>
<text class="t-sub" x="588" y="180">Conversion linker and callback label included.</text>
<path class="flow" d="M270,192 L270,222" marker-end="url(#ahg)"/>
<path class="flow" d="M730,192 L730,222" marker-end="url(#ahg)"/>
<rect class="box" x="60" y="224" width="420" height="76" rx="2"/>
<text class="t-tiny" x="84" y="248">Guardrail</text>
<text class="t-title" x="84" y="270">Skills + spend approval</text>
<text class="t-sub" x="84" y="288">Dry runs, conflict checks, human publish.</text>
<rect class="box" x="520" y="224" width="420" height="76" rx="2"/>
<rect class="pill" x="544" y="248" width="28" height="28" rx="2"/>
<image href="/logos/hubspot.svg" x="548" y="252" width="20" height="20"><title>HubSpot</title></image>
<text class="t-tiny" x="588" y="248">Form</text>
<text class="t-title" x="588" y="270">Callback form reports itself</text>
<text class="t-sub" x="588" y="288">Primary goal in Ads, lead stages in HubSpot.</text>
<path class="flow" d="M270,300 L270,326"/>
<path class="flow" d="M730,300 L730,326"/>
<path class="flow" d="M270,326 L730,326"/>
<path class="flow" d="M500,326 L500,354" marker-end="url(#ahg)"/>
<rect class="box" x="60" y="356" width="880" height="76" rx="2"/>
<rect class="pill" x="84" y="380" width="28" height="28" rx="2"/>
<image href="/logos/google.svg" x="88" y="384" width="20" height="20"><title>Google Ads</title></image>
<text class="t-tiny" x="128" y="380">One account</text>
<text class="t-title" x="128" y="402">The B2B Google Ads account</text>
<text class="t-sub" x="128" y="420">Changes arrive on the left path. Callbacks arrive on the right.</text>
<path class="flow dash" d="M60,394 L34,394 L34,154 L58,154" marker-end="url(#ahg)"/>
<text class="t-tiny" transform="translate(26,274) rotate(-90)" text-anchor="middle">reads results</text>
</svg>
</div>
<figcaption>Two paths meet at one account. Cursor changes the campaign. The landing page sends the conversion signal back.</figcaption>
</figure>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">04</span><h2>The campaign that launched</h2></div>
<div class="body">
<p class="big">Search only, London presence only, employer intent only.</p>
<ol class="stack">
<li><div>
<h3>Ad groups by role family</h3>
<p>Three live groups at launch: Bar &amp; Waiting Staff, Events Catering Staff, and Hospitality Generic. A fourth Waiting Staff Hosts group was merged in before launch once Semrush showed its volume was too thin to learn on its own.</p>
</div></li>
<li><div>
<h3>Exact and Phrase, never Broad at launch</h3>
<p>Eighty-eight keyword rows, forty-four unique terms, each in Exact and Phrase. Cursor pulled Semrush UK volumes, dropped zero-volume luxury long tails, and added higher-volume hire and staffing phrases that still read as employer intent.</p>
</div></li>
<li><div>
<h3>Negatives sized against Meta&rsquo;s lesson</h3>
<p>Meta Phase 1 and 2 had already proved that hospitality creative pulls jobseekers. Before Search went live, negatives grew from under a hundred terms to four hundred and forty-one, including work and student phrases, UK job boards and hospitality competitors. An automated conflict check skipped any negative that would have blocked a live keyword.</p>
</div></li>
<li><div>
<h3>RSA copy aligned with Meta</h3>
<p>Four Responsive Search Ads, all approved. Descriptions open with the same brand line used on Meta. Headlines split Agency and Hire language so we can see which employer phrasing wins. Sitelinks point at technology, roles, contact and service sections on the paid landing page.</p>
</div></li>
<li><div>
<h3>Conversion goal before scaling</h3>
<p>Primary goal: callback form submit. Secondary HubSpot lead stages sit behind it. Soft launch first, so search-term quality and the callback ping can be checked before spend grows.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">05</span><h2>What the day-one audit found</h2></div>
<div class="body">
<p class="big">Cursor read the live account the morning after launch and brought back four fixes.</p>
<ol class="stack">
<li><div>
<h3>Duplicate, conflicting UTMs on every click</h3>
<p>HubSpot&rsquo;s tracking template and a manual final URL suffix both stamped UTM parameters, with different values. That splits GA4 and HubSpot attribution and risks breaking sitelink fragments. Fix: clear the suffix and leave HubSpot as the single source.</p>
</div></li>
<li><div>
<h3>Overnight mobile traffic, not daytime buyers</h3>
<p>With Maximize Clicks and no ad schedule, most early spend landed on mobile searches outside London business hours. That is cheap inventory. It is also where jobseeker queries cluster. Fix: London business-hours schedule and a mobile bid cut.</p>
</div></li>
<li><div>
<h3>Search-term leaks past the negatives</h3>
<p>Early clicks concentrated on generic agency queries. Close variants still pulled wrong-city and jobseeker phrases the shared lists had not covered. Fix: add the missing negatives, plus a Non-London UK cities list, after another conflict check against live keywords.</p>
</div></li>
<li><div>
<h3>Tracking and assets unfinished</h3>
<p>The conversion tag was present in Tag Manager, but Enhanced Conversions were off and a HubSpot goal was miscategorized. Image assets and logos were missing. Fix: enable Enhanced Conversions, correct the goal type, upload Search image assets through the API, and prepare Editor imports for schedule, negatives, RSA refresh and audience exclusions.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">06</span><h2>How it came together</h2></div>
<div class="body">
<p>The work, step by step.</p>
<ol class="stack">
<li><div>
<h3>Connected Cursor to Google Ads</h3>
<p>I created the Cloud project OAuth client, linked the MCC, and confirmed Cursor could see the dedicated B2B account. Read-only first. Budget and goals stayed human steps in the UI.</p>
</div></li>
<li><div>
<h3>Built the campaign from the Second Brain brief</h3>
<p>Cursor drafted structure, keywords, negatives and RSA copy against the brief and Semrush UK volumes, then wrote local build scripts so the launch was a reviewed artifact, not a click path through Ads UI forms.</p>
</div></li>
<li><div>
<h3>Hardened negatives before enable</h3>
<p>We expanded the jobseeker and competitor lists, imported from the account&rsquo;s general B2B negatives only after a conflict check, and merged the thin Waiting Staff group so bidding had enough volume to learn.</p>
</div></li>
<li><div>
<h3>Soft-launched, then audited from the API</h3>
<p>The campaign went live the same day. The next morning Cursor pulled search terms, device and hour splits, conversion actions and tracking templates, and wrote the readout into the campaign&rsquo;s performance file.</p>
</div></li>
<li><div>
<h3>Shipped the fixes the MCP allows, prepared the rest</h3>
<p>Image assets went live through the Google Ads MCP. Schedule, UTM cleanup, negatives, RSA refresh and audience exclusions went out as verified Editor CSVs where the MCP has no write path yet. Every change logged back into the brief.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">07</span><h2>What stayed human</h2></div>
<div class="body">
<p class="big">Three decisions never left my hands.</p>
<ol class="stack">
<li><div>
<h3>Granting access</h3>
<p>Cloud project, OAuth client and account linking were mine. Cursor never created its own credentials.</p>
</div></li>
<li><div>
<h3>Approving spend</h3>
<p>Budget level, soft-launch pacing and when to scale waited for a yes.</p>
</div></li>
<li><div>
<h3>Publishing writes the API cannot make</h3>
<p>Editor imports and UI goal edits ran only after Cursor prepared the files and I applied them.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">08</span><h2>Where it stands</h2></div>
<div class="body">
<div class="metrics">
<div class="metric"><span class="fig">1 day</span><span class="cap">from Google Ads API access to a live London Search campaign</span></div>
<div class="metric"><span class="fig">88</span><span class="cap">Exact and Phrase keyword rows at launch, across three ad groups</span></div>
<div class="metric"><span class="fig">441</span><span class="cap">negative keywords protecting employer intent from day one</span></div>
<div class="metric"><span class="fig">4</span><span class="cap">Responsive Search Ads approved and serving at launch</span></div>
<div class="metric"><span class="fig">4</span><span class="cap">Search image assets validated and uploaded through the API</span></div>
<div class="metric"><span class="fig">6</span><span class="cap">Second Brain files in the campaign loop, from brief to learnings</span></div>
</div>
</div>
</div>
</section>
