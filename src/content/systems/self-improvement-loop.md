---
name: Self-improvement loop
context: production
status: live
year: November 2026
tier: featured
summary: An automated AI feedback loop that turns user complaints into tested, gated fixes.
seoTitle: "Self-Improving AI Feedback Loop & LLM Evals Case Study | Olga Neroda"
seoDescription: "How a self-improving AI feedback loop and LLM evaluation pipeline fixed 10 production defects, blocked 3 bad fixes, and cut wasted spend."
outcome: 10 real defects fixed on its own, 3 bad fixes blocked, 11 non-bugs closed before spend.
stack: [Cursor, Claude Code, OpenAI, Model Context Protocol]
categories: [AI, Sales Enablement]
flow:
  - Rep reports defect
  - Triage before spend
  - Reproduce and measure
  - Author and test fix
  - Gate against regressions
  - Beta to human release
topics:
  - Self-improving AI
  - AI feedback loop
  - LLM evaluation
  - AI evals
  - AI agent evaluation
  - Prompt optimization
  - AI quality assurance
  - AI guardrails
  - Human in the loop AI
  - AI agent monitoring
feedback: true
order: 10
lede:
  - "Most AI tools stop improving the day they ship. A user hits a broken layout or a rewritten line, works around it, and the next person hits the exact same bug a week later. We built a self-improving AI feedback loop on top of our [Sales Second Brain](/systems/second-brain/) to turn real user complaints into tested fixes, without letting unverified changes reach the team."
  - "Across twelve days of production usage, the loop fixed and kept 10 real defects on its own, closed 11 non-bugs before spending a dollar, refused 3 bad fixes at the final check, and skipped 9 cases it could not reproduce. Every kept fix ships to beta first and waits for human approval before going live."
---

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">01</span><h2>At a glance</h2></div>
<div class="body">
<dl class="facts">
<div><dt>Role</dt><dd>AI Martech Manager. Owned the loop design, triage rules, LLM evaluation gates, and release governance.</dd></div>
<div><dt>Window measured</dt><dd>17 to 29 November 2026, run against real sales-team complaints from daily production use of the <a href="/systems/second-brain/">Sales Second Brain</a>.</dd></div>
<div><dt>What it updates</dt><dd>Skill instructions, always-on layout rules, and automated page checks behind branded one-pagers and brochures.</dd></div>
<div><dt>Guardrails</dt><dd>Triage before spend, reproduction required, regression checks on unseen briefs, and human sign-off before any stable release.</dd></div>
<div><dt>ROI impact</dt><dd>Compounding quality improvements without permanent manual prompt babysitting, while stopping wasted spend on non-bugs and weak fixes.</dd></div>
</dl>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">02</span><h2>Why build a self-improvement loop</h2></div>
<div class="body">
<p class="big">Fixing AI defects one ticket at a time does not scale, and fixing them without evals makes the system worse.</p>
<ol class="stack">
<li><div>
<h3>Small AI defects quietly kill adoption</h3>
<p>When dozens of sellers generate client-facing pages every week, recurring faults pile up fast: a lone word dangling on a heading, a client logo trapped in a white box, a photo slicing the top of a head, or lines the rep dictated getting quietly reworded. Fixing each complaint by hand turns the product owner into a permanent bottleneck.</p>
</div></li>
<li><div>
<h3>Unchecked prompt optimization creates regressions</h3>
<p>Editing an instruction to solve one complaint often breaks two layouts nobody re-tested. Without structured AI agent evaluation across both the failing brief and unseen requests, a &ldquo;fix&rdquo; is just a guess pushed into production.</p>
</div></li>
<li><div>
<h3>Most feedback should stop before a model runs</h3>
<p>Not every complaint is a system defect. People ask for new additions after seeing a draft, flag a delivery issue, or report a PDF viewer artifact. A closed-loop AI system only delivers ROI if it triages noise out before spending budget on a rewrite.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">03</span><h2>How the gated loop works</h2></div>
<div class="body">
<figure>
<p class="scroll-hint">Scroll to see the full diagram</p>
<div class="diagram pastel-c">
<svg viewBox="0 0 1000 320" role="img" aria-label="Five-stage self-improving AI feedback loop. Stage 1 triages complaints before spend, closing 11 of 30 non-bugs early. Stage 2 reproduces the defect, skipping 9 unreproduced cases at zero fix cost. Stage 3 authors and tests a fix. Stage 4 gates against unseen requests and brand checks, sending weak fixes back for rework or refusing 3 bad fixes at the last check. Stage 5 ships kept fixes to beta first and requires human approval for a stable release.">
<defs>
<marker id="ahsi" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--text)"/>
</marker>
</defs>
<rect class="box" x="16" y="40" width="176" height="104" rx="2"/>
<text class="t-tiny" x="36" y="68">01 · filter</text>
<text class="t-stage" x="36" y="98">Triage</text>
<text class="t-sub" x="36" y="122">Close non-bugs first</text>
<rect class="box" x="212" y="40" width="176" height="104" rx="2"/>
<text class="t-tiny" x="232" y="68">02 · verify</text>
<text class="t-stage" x="232" y="98">Reproduce</text>
<text class="t-sub" x="232" y="122">Prove on real brief</text>
<rect class="box" x="408" y="40" width="176" height="104" rx="2"/>
<text class="t-tiny" x="428" y="68">03 · author</text>
<text class="t-stage" x="428" y="98">Fix &amp; test</text>
<text class="t-sub" x="428" y="122">Edit rules and checks</text>
<rect class="box" x="604" y="40" width="176" height="104" rx="2"/>
<text class="t-tiny" x="624" y="68">04 · evals</text>
<text class="t-stage" x="624" y="98">Gate</text>
<text class="t-sub" x="624" y="122">Unseen + brand checks</text>
<rect class="box ink" x="800" y="40" width="176" height="104" rx="2"/>
<text class="t-tiny on-ink" x="820" y="68">05 · ship</text>
<text class="t-stage on-ink" x="820" y="98">Release</text>
<text class="t-sub on-ink" x="820" y="122">Beta, then human yes</text>
<path class="flow strong" d="M192,92 L210,92" marker-end="url(#ahsi)"/>
<path class="flow strong" d="M388,92 L406,92" marker-end="url(#ahsi)"/>
<path class="flow strong" d="M584,92 L602,92" marker-end="url(#ahsi)"/>
<path class="flow strong" d="M780,92 L798,92" marker-end="url(#ahsi)"/>
<path class="flow strong dash" d="M692,144 L692,208 L496,208 L496,146" marker-end="url(#ahsi)"/>
<rect class="knock" x="514" y="194" width="160" height="24"/>
<text class="t-title" x="594" y="211" text-anchor="middle">Refused: rework</text>
<text class="t-sub" x="500" y="264" text-anchor="middle">Early exits save budget: 11 of 30 closed at triage, 9 skipped when not reproduced, 3 refused at the final gate.</text>
<text class="t-sub" x="500" y="286" text-anchor="middle">Only fixes that pass both the original request and unseen briefs reach human release review.</text>
</svg>
</div>
<figcaption>The value of an AI quality assurance loop sits in its gates. Stopping early on noise and blocking weak fixes protects both budget and user trust.</figcaption>
</figure>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">04</span><h2>Twelve days in production</h2></div>
<div class="body">
<p class="big">Every number below comes straight from the loop&rsquo;s own decision records, 17 to 29 November.</p>
<div class="metrics">
<div class="metric"><span class="fig">10</span><span class="cap">production defects fixed and kept on its own across real rep requests</span></div>
<div class="metric"><span class="fig">11 / 30</span><span class="cap">findings in the latest cycle closed before any spend, each with a documented reason</span></div>
<div class="metric"><span class="fig">3</span><span class="cap">proposed fixes refused at the final check so bad changes never reached users</span></div>
<div class="metric"><span class="fig">9</span><span class="cap">unreproduced cases skipped with zero fix spend, with 3 kept on release watch</span></div>
<div class="metric"><span class="fig">0</span><span class="cap">brand regressions permitted across up to 23 checks per kept fix</span></div>
<div class="metric"><span class="fig">1</span><span class="cap">human approval gate before any beta fix promotes to the stable release</span></div>
</div>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">05</span><h2>What the loop fixed on its own</h2></div>
<div class="body">
<p class="big">Ten real defects closed across copy fidelity, layout measurement, and brand polish.</p>
<ol class="stack">
<li><div>
<h3>Keeping the rep&rsquo;s exact words intact</h3>
<p>Dictated lines used to get quietly reworded on the page; the loop updated the instructions so dictated copy reaches the page word for word (7 of 8 clean on the failing request, 2 of 2 on unseen briefs). It also eliminated literal <code>[CTA]</code> placeholders in favor of a plain next step (8 of 8 clean) and stopped the engine from inventing unrequested footer text when the brief did not supply one (6 of 6 clean, 9 brand checks improved).</p>
</div></li>
<li><div>
<h3>Measuring typography and spacing instead of guessing</h3>
<p>The loop fixed headings leaving a single word alone on their last line (8 of 8 clean), kept short headings on one line even after follow-up typeface edits (8 of 8 clean, 6 brand checks improved), and stopped brochure text from overflowing the page edge (8 of 8 clean). When content sat off-center in a box, the gate refused round one after measuring step numbers 1.3 mm over the top; round two passed 8 of 8.</p>
</div></li>
<li><div>
<h3>Upgrading from AI judges to hard measurements</h3>
<p>One squeezed section dropped body text to 6.2 pt, and three AI-judge questions could not see it. The loop switched to measuring rendered type size directly and enforced a 7 pt floor. Round one was refused after an unseen page dropped to 6.5 pt and the assistant tried to hand-build a page; round two passed 8 of 8 with zero regressions.</p>
</div></li>
<li><div>
<h3>Protecting logos and faces on every page</h3>
<p>When a client logo appeared inside a white box on a dark header, the loop added a page check and fixed placement so logos sit straight on the header (6 of 6 clean). On photo framing, round one was refused when one of three crops still clipped the top of a head; round two passed 6 of 6 clean.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">06</span><h2>Why saying no is the real guardrail</h2></div>
<div class="body">
<p class="big">A self-improving AI system earns trust from what it refuses to change.</p>
<ol class="stack">
<li><div>
<h3>11 of 30 findings closed before any spend</h3>
<p>In the latest full cycle, seven items were new requests made after seeing the first draft rather than faults in the original page, three were chat or delivery issues outside page generation, and one was a PDF viewer artifact. Closing them at triage matched a human answer key and saved unnecessary model runs.</p>
</div></li>
<li><div>
<h3>3 fixes refused at the final check</h3>
<p>One spacing fix worked on synthetic practice briefs but failed on a real request it had never seen. Another failed because no client logo file existed, so the case now routes to an admin as an asset request instead of looping forever. A third still thinned the rep&rsquo;s points on page two. In all three cases, today&rsquo;s plugin stayed untouched.</p>
</div></li>
<li><div>
<h3>9 unreproduced cases paid zero fix cost</h3>
<p>Two cases depended on private attachments the replay did not hold, four could not be cleanly separated by the evaluator, and three rendered clean across five runs on two models. None triggered a blind prompt rewrite. The three that did not reproduce stay on a release watch until real evidence appears.</p>
</div></li>
</ol>
</div>
</div>
</section>

<section>
<div class="wrap grid">
<div class="sec-head"><span class="num">07</span><h2>Human in the loop and ROI</h2></div>
<div class="body">
<p class="big">Autonomous fixing, human release control.</p>
<p>All ten kept fixes roll out together as a single release. Every fix ships to a beta channel first, and promoting to stable requires an admin&rsquo;s explicit approval with the full decision report attached.</p>
<p>That balance is where the ROI comes from. Instead of burning engineering and marketing hours chasing the same layout, typography, and copy bugs every week, the AI feedback loop reproduces the fault, proves the fix across real and unseen briefs, filters out noise before spending tokens, and hands a person a clean decision to approve.</p>
</div>
</div>
</section>
