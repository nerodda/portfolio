---
name: Google Ads MCP agent
context: production
status: live
year: December 2026
tier: featured
summary: B2B Google Ads run through the Google Ads MCP server in Cursor, as a weekly loop.
seoTitle: "Google Ads MCP in Practice: B2B Search Ops from Cursor | Olga Neroda"
seoDescription: "How we run B2B Google Ads through the Google Ads MCP server in Cursor: what the agent reads, what it changes, and where Editor imports fill the gaps."
outcome: Weekly Search ops from Cursor, without living in the Ads UI.
stack: [Cursor, Google Ads, Semrush, HubSpot, Google Tag Manager]
categories: [Marketing, AI, Paid Media]
flow:
  - Ask in Cursor
  - Pull live Ads data
  - Propose changes
  - Approve and apply
  - Record in the Second Brain
topics:
  - Google Ads MCP
  - Google Ads MCP server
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
  - "Google Ads has an MCP server, and our B2B Search work runs through it. Cursor connects to the account via the Google Ads MCP, so I ask for a review in plain English, the agent pulls the live account, proposes the next moves with reasons, and applies what I approve. The Ads UI is for confirmation, not the place the work happens."
  - "The same [Second Brain](/systems/second-brain/) campaign loop we use for [Meta](/systems/meta-ads-agent/) holds the brief, performance and learnings. Each review starts from the last one, so the account improves as a habit, not as a one-off rebuild."
---

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">01</span><h2>At a glance</h2></div>
<div class="body">
<dl class="facts">
<div><dt>Role</dt><dd>AI Martech Manager. I set direction and approve spend. Cursor does the reading, drafting and most of the account work.</dd></div>
<div><dt>Cadence</dt><dd>A repeating ops loop. Reviews run whenever we need them, with a weekly readout as the default rhythm.</dd></div>
<div><dt>Surface</dt><dd>Cursor, connected to Google Ads through the Google Ads MCP server. Editor imports cover writes the MCP cannot make yet.</dd></div>
<div><dt>Campaign type</dt><dd>B2B Search. Employer-intent keywords, shared negatives against jobseeker bleed, callback conversion as the goal.</dd></div>
<div><dt>Guardrails</dt><dd>Read before write. Conflict checks on negatives. I approve anything that changes spend or goes live.</dd></div>
<div><dt>Recorded in</dt><dd>One campaign folder in the Second Brain. Performance snapshots and learnings append. Nothing important lives only in chat.</dd></div>
</dl>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">02</span><h2>What the Google Ads MCP can and can&rsquo;t do</h2></div>
<div class="body">
<p class="big">The MCP server covers most of the weekly work. Editor imports cover the rest.</p>
<ol class="stack">
<li><div>
<h3>What it reads</h3>
<p>Campaigns, keywords, search terms, devices, hours, assets and conversion actions, straight from the live account. That is enough to answer most &ldquo;why did spend land there?&rdquo; questions without opening the Ads UI.</p>
</div></li>
<li><div>
<h3>What it changes</h3>
<p>Negative keywords, bid and schedule adjustments, RSA copy and assets. Each one comes back as a proposal with a reason first, and whatever the API allows, Cursor applies once I approve it.</p>
</div></li>
<li><div>
<h3>What it can&rsquo;t do yet</h3>
<p>Some writes are not available through the MCP. For those, Cursor prepares a Google Ads Editor import instead, so the change is still drafted by the agent and reviewed before it goes in.</p>
</div></li>
<li><div>
<h3>What it is not allowed to do</h3>
<p>Budget, pacing and publishing stay with a person. That is a choice, not a limit of the MCP: the agent works inside the access I granted and never decides spend.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">03</span><h2>What runs day to day</h2></div>
<div class="body">
<p class="big">The same five steps, every review.</p>
<ol class="stack">
<li><div>
<h3>Ask in Cursor</h3>
<p>A plain request starts it: review the campaign, check search terms, tighten negatives, refresh ads, or explain why spend landed where it did.</p>
</div></li>
<li><div>
<h3>Pull the live account</h3>
<p>Cursor reads campaigns, keywords, search terms, devices, hours, assets and conversion actions through the Google Ads connection. Semrush and HubSpot fill in demand and lead quality when the question needs them.</p>
</div></li>
<li><div>
<h3>Propose with reasons</h3>
<p>Changes come back as a short list: what to do, why, and what to check next. Bid and schedule moves, negative keywords, RSA copy, audience exclusions and tracking hygiene all land in that format.</p>
</div></li>
<li><div>
<h3>Approve, then apply</h3>
<p>I decide what ships. Cursor applies what the API allows and prepares Editor imports for the rest. Spend and publish stay human.</p>
</div></li>
<li><div>
<h3>Record the loop</h3>
<p>The readout and the decisions go into the Second Brain the same day. The next review opens there first, so we do not re-learn the account from a blank chat.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">04</span><h2>How it works</h2></div>
<div class="body">
<figure>
<p class="scroll-hint">Scroll to see the full diagram</p>
<div class="diagram pastel-c">
<svg viewBox="0 0 1000 280" role="img" aria-label="The Google Ads ops loop. Ask in Cursor, pull live data, propose changes, approve and apply, then record in the Second Brain. The loop repeats.">
<defs>
<marker id="ahg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--text)"/>
</marker>
</defs>
<rect class="box" x="16" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="36" y="68">01</text>
<text class="t-stage" x="36" y="98">Ask</text>
<text class="t-sub" x="36" y="120">Plain English in Cursor</text>
<rect class="box" x="212" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="232" y="68">02</text>
<text class="t-stage" x="232" y="98">Pull</text>
<text class="t-sub" x="232" y="120">Live Ads data</text>
<rect class="box" x="408" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="428" y="68">03</text>
<text class="t-stage" x="428" y="98">Propose</text>
<text class="t-sub" x="428" y="120">Changes with reasons</text>
<rect class="box" x="604" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="624" y="68">04</text>
<text class="t-stage" x="624" y="98">Apply</text>
<text class="t-sub" x="624" y="120">After human approval</text>
<rect class="box ink" x="800" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny on-ink" x="820" y="68">05</text>
<text class="t-stage on-ink" x="820" y="98">Record</text>
<text class="t-sub on-ink" x="820" y="120">Second Brain update</text>
<path class="flow strong" d="M192,90 L210,90" marker-end="url(#ahg)"/>
<path class="flow strong" d="M388,90 L406,90" marker-end="url(#ahg)"/>
<path class="flow strong" d="M584,90 L602,90" marker-end="url(#ahg)"/>
<path class="flow strong" d="M780,90 L798,90" marker-end="url(#ahg)"/>
<path class="flow strong dash" d="M888,140 L888,200 L104,200 L104,142" marker-end="url(#ahg)"/>
<rect class="knock" x="372" y="186" width="256" height="24"/>
<text class="t-title" x="500" y="203" text-anchor="middle">Repeats every review</text>
<text class="t-sub" x="500" y="250" text-anchor="middle">The Ads UI is for confirmation. The work happens in Cursor.</text>
</svg>
</div>
<figcaption>A recurring ops loop, not a one-off build. Each review ends by feeding the next one.</figcaption>
</figure>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">05</span><h2>What Cursor runs through the MCP each week</h2></div>
<div class="body">
<p class="big">The recurring work falls into a few jobs.</p>
<ol class="stack">
<li><div>
<h3>Search-term hygiene</h3>
<p>Cursor reads which queries spent money, flags wrong-intent matches, and proposes negatives after checking they will not block live keywords. That is the weekly job that keeps employer intent clean.</p>
</div></li>
<li><div>
<h3>Where and when spend lands</h3>
<p>Device and hour splits show whether budget is buying daytime buyers or cheap overnight mobile traffic. Schedule and bid adjustments come back as proposals with a review date, not as silent changes.</p>
</div></li>
<li><div>
<h3>Creative and assets</h3>
<p>RSA copy, sitelinks and image assets get refreshed from the brief and brand rules. Cursor drafts the next version, I approve the line, then it ships through the API or an Editor import.</p>
</div></li>
<li><div>
<h3>Tracking and lead quality</h3>
<p>Conversion goals, Tag Manager and HubSpot lead stages get checked as part of the same review. An agent that optimizes on broken tracking only gets faster at the wrong thing, so measurement stays in the loop.</p>
</div></li>
<li><div>
<h3>Account memory</h3>
<p>Every material move is written into the campaign folder. The next &ldquo;review the campaign&rdquo; prompt starts from that record, so the method stays stable across sessions.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">06</span><h2>What stayed human</h2></div>
<div class="body">
<p class="big">Three decisions never left my hands.</p>
<ol class="stack">
<li><div>
<h3>Access</h3>
<p>I connected the Google Ads account. Cursor works inside that permission. It does not create its own credentials.</p>
</div></li>
<li><div>
<h3>Spend</h3>
<p>Budget level, pacing and when to scale wait for a yes.</p>
</div></li>
<li><div>
<h3>Direction</h3>
<p>Which markets, which offer and what &ldquo;good&rdquo; means stay with me. Cursor proposes. I choose.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">07</span><h2>Where it stands</h2></div>
<div class="body">
<div class="metrics">
<div class="metric"><span class="fig">5</span><span class="cap">steps in the repeating ops loop, from ask to Second Brain record</span></div>
<div class="metric"><span class="fig">0</span><span class="cap">day-to-day work that requires living in the Google Ads UI</span></div>
<div class="metric"><span class="fig">1</span><span class="cap">campaign folder that carries brief, performance and learnings forward</span></div>
<div class="metric"><span class="fig">3</span><span class="cap">human gates on every cycle: access, spend and direction</span></div>
</div>
</div>
</div>
</section>
