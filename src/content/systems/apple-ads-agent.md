---
name: Agent-run Apple Search Ads
context: production
status: live
year: November 2026
tier: featured
summary: Apple Search Ads for an iOS game, run end to end by Claude Code.
seoTitle: "Apple Search Ads on Autopilot with Claude Code | Olga Neroda"
seoDescription: "How Claude Code set up, launched and optimized Apple Search Ads for an iOS game, from keyword research to weekly reviews tied to revenue."
outcome: Setup, launch, analytics and weekly optimization, with no dashboard work.
stack: [Claude Code, Apple Ads, Telegram]
categories: [Marketing, AI, Paid Media]
flow: [API access, Keyword plan, Campaign launch, Revenue-linked metrics, Weekly optimization]
topics:
  - Apple Search Ads
  - Apple Ads API
  - AI agents for paid media
  - Mobile app marketing
  - Claude Code skills
  - Marketing measurement
  - Cost per paying user
  - AI marketing automation
feedback: false
order: 11
lede:
  - "I launched and ran Apple Search Ads for my iOS game entirely through Claude Code. There was no agency, no marketing team and no manual work in the Apple Ads dashboard. Claude handled setup, launch, analytics and every optimization."
  - "The app is [Where&When: History Guessr](https://www.whereandwhen.online/), a daily history game built around AI-generated scenes of real events. The case study shows how far AI marketing automation can go in mobile app marketing today."
---

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">01</span><h2>At a glance</h2></div>
<div class="body">
<dl class="facts">
<div><dt>Role</dt><dd>Solo operator. I granted access, approved spend and set direction. Claude Code did the rest.</dd></div>
<div><dt>App</dt><dd><a href="https://www.whereandwhen.online/">Where&amp;When: History Guessr</a>, a daily iOS history game.</dd></div>
<div><dt>Timeframe</dt><dd>November 2026. The first three stages ran once. Measuring and updating repeat every week.</dd></div>
<div><dt>Surface</dt><dd>Claude Code, connected to the Apple Ads API. Campaigns are scripts, not form fills.</dd></div>
<div><dt>Guardrails</dt><dd>Read-only first. Dry runs before every launch. I approve anything that spends money.</dd></div>
<div><dt>Measured with</dt><dd>Installs linked to play, return, signup and Pro purchase. A daily Telegram digest and instant purchase alerts.</dd></div>
</dl>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">02</span><h2>What was built</h2></div>
<div class="body">
<p class="big">One loop. Five stages. Three of them run once; two repeat every week.</p>
<p><strong>Access.</strong> An API user on the Apple Ads account, with keys and a connection Claude wrote and checked against the dashboard before changing anything.</p>
<p><strong>Campaigns as code.</strong> Keywords grouped by intent, each with its own bidding logic. Every launch starts as a dry run. Later moves, such as a restructure or a new country, take one command each.</p>
<p><strong>Measurement past the install.</strong> Apple Ads stops at the install. Claude links each install to whether the player played, came back, signed up and bought Pro, then packages the method as a reusable skill.</p>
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
<svg viewBox="0 0 1000 280" role="img" aria-label="The Apple Ads loop in five stages. Connect once, plan keywords once, launch once. Measure and update repeat every week.">
<defs>
<marker id="aha" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--text)"/>
</marker>
</defs>
<rect class="box" x="16" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="36" y="68">01 · once</text>
<text class="t-stage" x="36" y="98">Connect</text>
<text class="t-sub" x="36" y="120">API user and keys</text>
<rect class="box" x="212" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="232" y="68">02 · once</text>
<text class="t-stage" x="232" y="98">Plan</text>
<text class="t-sub" x="232" y="120">Keywords by intent</text>
<rect class="box" x="408" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="428" y="68">03 · once</text>
<text class="t-stage" x="428" y="98">Launch</text>
<text class="t-sub" x="428" y="120">Dry run, then live</text>
<rect class="box" x="604" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny" x="624" y="68">04 · weekly</text>
<text class="t-stage" x="624" y="98">Measure</text>
<text class="t-sub" x="624" y="120">Install to revenue</text>
<rect class="box ink" x="800" y="40" width="176" height="100" rx="2"/>
<text class="t-tiny on-ink" x="820" y="68">05 · weekly</text>
<text class="t-stage on-ink" x="820" y="98">Update</text>
<text class="t-sub on-ink" x="820" y="120">Bids, countries, terms</text>
<path class="flow strong" d="M192,90 L210,90" marker-end="url(#aha)"/>
<path class="flow strong" d="M388,90 L406,90" marker-end="url(#aha)"/>
<path class="flow strong" d="M584,90 L602,90" marker-end="url(#aha)"/>
<path class="flow strong" d="M780,90 L798,90" marker-end="url(#aha)"/>
<path class="flow strong dash" d="M888,140 L888,200 L692,200 L692,142" marker-end="url(#aha)"/>
<rect class="knock" x="708" y="186" width="160" height="24"/>
<text class="t-title" x="788" y="203" text-anchor="middle">Weekly loop</text>
<text class="t-sub" x="500" y="250" text-anchor="middle">Stages 1 to 3 run once. Measuring and updating repeat every week.</text>
</svg>
</div>
<figcaption>The Apple Ads loop. Setup runs once. Measurement and optimization keep going.</figcaption>
</figure>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">04</span><h2>The five stages</h2></div>
<div class="body">
<ol class="stack">
<li><div>
<h3>Connecting Claude Code to Apple Ads</h3>
<p>The only manual step was granting access. I added an API user to the Apple Ads account. Claude generated the keys, wrote the connection and checked its first reports against the dashboard before changing anything. When Apple moved to a new Ads API, Claude migrated everything in one session.</p>
</div></li>
<li><div>
<h3>Keyword research and campaign plan</h3>
<p>Claude chose keywords from Apple&rsquo;s search popularity data and grouped them by intent: the app&rsquo;s own name, similar games, category terms and broad discovery terms. Each group got its own bidding logic, so results could be compared like for like.</p>
</div></li>
<li><div>
<h3>Launching campaigns through the API</h3>
<p>Claude built the campaign as a script instead of filling in forms. Every launch ran first as a dry run showing exactly what would be created, and went live once I approved. Later moves, such as a restructure or a new country, took one command each.</p>
</div></li>
<li><div>
<h3>Skills for ads and business metrics</h3>
<p>Apple Ads reports stop at the install. Claude linked each install to what happened next: whether the player played, came back, signed up and bought a Pro subscription. A daily Telegram digest and instant purchase alerts keep me informed without opening a dashboard.</p>
<p>Claude then packaged this method as a skill, a saved set of instructions it loads when needed. The skill knows which reports to pull, which test installs to leave out, and that keywords are judged by cost per active or paying player, not cost per install. &ldquo;Run the weekly ads review&rdquo; now gets the same answer in any session.</p>
</div></li>
<li><div>
<h3>Weekly optimization</h3>
<p>Claude reviews the campaign every week and proposes changes to me, each with a reason and a review date: bid tests, new countries, blocking irrelevant search terms. Its biggest findings were that the cheapest installs were not the best ones, and that players from ads behave just like players who find the app on their own.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">05</span><h2>What stayed human</h2></div>
<div class="body">
<p class="big">Three decisions never left my hands.</p>
<ol class="stack">
<li><div>
<h3>Granting access</h3>
<p>I added the API user. Claude never created its own credentials.</p>
</div></li>
<li><div>
<h3>Approving spend</h3>
<p>Every dry run that would create or change paid campaigns waited for a yes before going live.</p>
</div></li>
<li><div>
<h3>Setting direction</h3>
<p>Which markets to focus on, and what &ldquo;good&rdquo; means for the app, stayed with me. Claude proposed. I chose.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">06</span><h2>Lessons for other app makers</h2></div>
<div class="body">
<ol class="stack">
<li><div>
<h3>Start read-only, then let the AI make changes</h3>
<p>Claude checked its first reports against the dashboard before it was allowed to touch bids or structure.</p>
</div></li>
<li><div>
<h3>Connect ads to revenue from day one</h3>
<p>Cost per install is a weak signal. Cost per active or paying player is the number that matters.</p>
</div></li>
<li><div>
<h3>Turn your analysis method into a skill</h3>
<p>A saved skill makes &ldquo;run the weekly ads review&rdquo; return the same judgment in any session, including which test installs to ignore.</p>
</div></li>
<li><div>
<h3>Give every change a review date</h3>
<p>Each proposed bid test, country or negative keyword comes with a reason and a date to check it again.</p>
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
<div class="metric"><span class="fig">0</span><span class="cap">manual work in the Apple Ads dashboard after the API user was added</span></div>
<div class="metric"><span class="fig">5</span><span class="cap">stages in the loop, from API access to weekly optimization</span></div>
<div class="metric"><span class="fig">1</span><span class="cap">Claude Code skill that standardizes the weekly ads review</span></div>
<div class="metric"><span class="fig">3</span><span class="cap">human gates: access, spend approval and market direction</span></div>
</div>
</div>
</div>
</section>
