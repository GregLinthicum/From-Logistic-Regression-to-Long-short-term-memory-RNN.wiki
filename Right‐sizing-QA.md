# Digital transformation era Testing
<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">

</head>

<body lang=EN-US style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal>Digital transformation era Testing:</p>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>In today’s</span><span style='font-size:
12.0pt;font-family:"Arial",sans-serif'>&#8239;</span><span style='font-size:
12.0pt'>“</span><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>cloud&#8209;first,
API&#8209;everywhere</span><span style='font-size:12.0pt'>”</span><span
style='font-size:12.0pt;font-family:"Times New Roman",serif'> banking programs,
most defects (and most test effort) cluster in just a few areas</span><span
style='font-size:12.0pt'>—</span><span style='font-size:12.0pt;font-family:
"Times New Roman",serif'> and they</span><span style='font-size:12.0pt'>’</span><span
style='font-size:12.0pt;font-family:"Times New Roman",serif'>re not the old UI
click&#8209;paths.</span></p>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Where the bulk of bugs now live</span></b></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Area</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Typical
   failure modes</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Why
   it dominates QA hours</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Data migration
  &amp; lineage</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>truncation,
  type/precision loss, referential breaks, PII mis&#8209;mapping, regulatory
  reporting gaps</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Legacy &#8594;
  microservice/data&#8209;lake moves involve terabytes and hundreds of tables;
  every record needs proof of correctness.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>API contracts</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>wrong field
  names/enums, version drift, backward&#8209;compat, rate&#8209;limiting</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Apps are now
  “lego&#8209;bricks” glued by REST/gRPC events. One bad contract ripples
  across ten teams.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Security &amp;
  compliance</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>authN/authZ
  gaps, secrets in logs, insecure defaults, OWASP API Top&#8209;10</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Regulators treat
  these as “zero&#8209;defect” zones; automated scanning + pen&#8209;testing is
  mandatory.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Resilience /
  distributed&#8209;system limits</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>timeouts, retry
  storms, idempotency, chaos events</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Cloud banking
  must target 99.99&#8239;%+, so fault&#8209;injection and chaos tests are a
  day&#8209;one requirement.</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>UI/regression click&#8209;throughs still
matter for the customer&#8209;facing app, but they’re a thin wrapper on deep
service layers—&#8239;and most are now covered by synthetic monitoring in prod.</span></p>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Where to spend QA energy &amp; headcount</span></b></p>

<ol start=1 type=1>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Data&#8209;centric testing teams (30&#8209;40&#8239;%)</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'><br>
     *&#8239;Schema&#8209;diff &amp; reconciliation automation (e.g., AWS SCT,
     db&#8209;compare, Great Expectations).<br>
     *&#8239;Golden&#8209;record generation, sampling strategies, regulatory
     “prove&#8209;it” packs.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Contract&#8209;first/API testing
     engineers (25&#8209;30&#8239;%)</span></b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'><br>
     *&#8239;Maintain shared OpenAPI/gRPC&#8239;IDLs; auto&#8209;generate
     consumer&#8209;driven tests (PACT, Dredd).<br>
     *&#8239;Version&#8209;compat matrices and rollback drills.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>SecDevOps / AppSec (15&#8209;20&#8239;%)</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'><br>
     *&#8239;Static + dynamic scans in the pipeline, secrets&#8209;detection,
     SBOM attestation.<br>
     *&#8239;Red&#8209;team style abuse&#8209;case design.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Reliability &amp; chaos testers (10&#8209;15&#8239;%)</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'><br>
     *&#8239;Game&#8209;day scripts, latency/failover thresholds, capacity
     fuzzing.<br>
     *&#8239;Use of tools like Litmus or Gremlin integrated into CI/CD.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Thin UI / end&#8209;to&#8209;end
     smoke (5&#8239;% or less)</span></b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'><br>
     *&#8239;Crit&#8209;path user journeys with Playwright/Cypress + prod
     synthetics; focus on accessibility &amp; visual diffs.</span></li>
</ol>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Skill mix to hire or upskill</span></b></p>

<ul type=disc>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>SDET/Data Engineers</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>: SQL/ETL
     fluency, Python for validation harnesses.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>API SDETs</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>:
     Postman/Newman, contract mocking, k6/Locust for perf.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Security testers</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>: OWASP&#8209;SAMM
     knowledge, IaC scanning.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Site&#8209;reliability&#8209;minded
     QA</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>:
     chaos engineering, observability stacks (OpenTelemetry, Grafana).</span></li>
</ul>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Key takeaways</span></b></p>

<ul type=disc>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Yes, data migration is the single
     largest test workload</span></b><span style='font-size:12.0pt;font-family:
     "Times New Roman",serif'> in most digital&#8209;transformation
     programs—plan for specialized tooling and sustained effort, not a one&#8209;off
     cutover.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Shift QA left and down&#8209;stack</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>: the earlier
     a bad schema/map or insecure API is caught, the cheaper the fix; UI tests
     alone won’t find it.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Automate the boring, probe the
     unknown</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>:
     invest in pipelines that gate merges on contracts, security, and data&#8209;quality
     metrics, freeing human testers to explore edge&#8209;cases and resilience.</span></li>
</ul>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>In short: allocate headcount to data
integrity, API contracts, and security/resilience automation; keep just a slim
layer for traditional manual UI regression. That’s where quality makes or
breaks a modern banking transformation.</span></p>
<p class=MsoNormal>&nbsp;</p>
</div>
</body>
</html>


# Motivations were many 

<html>
<body>
<!--StartFragment--><html><head></head><body><p>The <strong>CGI Federal / Healthcare.gov (ACA) launch failure in 2013</strong> is a textbook case of <strong>time pressure-driven QA erosion</strong>, but not of deliberate or malicious cutting. Here's a more detailed breakdown:</p>
<hr>
<h2>🩺 CGI Federal and the Healthcare.gov Disaster (2013)</h2>
<h3>📌 <strong><a HREF="https://www.washingtonpost.com/news/wonk/wp/2013/10/16/meet-cgi-federal-the-company-behind-the-botched-launch-of-healthcare-gov">Background</a></strong></h3>
<ul>
<li>
<p>CGI Federal was the main contractor responsible for developing Healthcare.gov, the federal health insurance exchange website mandated under the Affordable Care Act.</p>
</li>
<li>
<p>The site was supposed to support millions of users shopping for and enrolling in health insurance.</p>
</li>
</ul>
<hr>
<h3>🔧 <strong>What Went Wrong?</strong></h3>
<h4>1. <strong>Time Pressure &amp; Political Deadlines</strong></h4>
<ul>
<li>
<p><strong>Primary driver</strong>: Launch had a hard political deadline (October 1, 2013) tied to ACA legislation.</p>
</li>
<li>
<p><strong>Result</strong>: QA was <strong>constrained or compressed</strong>, not outright cut, to meet the immovable launch date.</p>
</li>
<li>
<p>The system was still under <strong>active development and integration</strong> just days before launch.</p>
</li>
</ul>
<h4>2. <strong>Fragmented Architecture</strong></h4>
<ul>
<li>
<p>Over <strong>55 contractors</strong> were involved, including CGI, QSSI, and others.</p>
</li>
<li>
<p>No single systems integrator was clearly responsible for <strong>end-to-end QA</strong>.</p>
</li>
<li>
<p>Integration testing occurred very late—some estimates say <strong>end-to-end tests only began a couple of weeks before launch</strong>.</p>
</li>
</ul>
<h4>3. <strong>Scalability Testing Deprioritized</strong></h4>
<ul>
<li>
<p>Load testing was minimal. The site crashed with just a few hundred simultaneous users in early tests.</p>
</li>
<li>
<p>It was expected to handle tens of thousands at launch.</p>
</li>
</ul>
<h4>4. <strong>Government Oversight Failures</strong></h4>
<ul>
<li>
<p>The Centers for Medicare and Medicaid Services (CMS) took on the systems integrator role but <strong>lacked technical capacity</strong> to manage such a complex QA process.</p>
</li>
<li>
<p>Reports indicate that <strong>QA risks were acknowledged</strong> but not escalated or acted upon effectively.</p>
</li>
</ul>
<hr>
<h3>🧠 <strong>Intent vs. Outcome</strong></h3>

Aspect | What Happened
-- | --
QA Cuts | No malicious QA cuts—just repeated deprioritization of integration and performance testing under timeline pressure.
QA Awareness | Problems were known, but assumed manageable or fixable post-launch.
Suppression of Warnings | No strong evidence of whistleblower suppression; issues were raised internally and in government reviews.
Postmortem Outcome | Massive public failure, forced contractor shakeups, and rescue by tech experts ("tech surge" led by Mikey Dickerson).
Root Cause Summary | Complexity + time pressure + lack of centralized QA control.


<hr>
<h3>🎯 Summary</h3>
<blockquote>
<p><strong>This was not a story of QA being maliciously or negligently eliminated.</strong> Rather, <strong>well-intentioned program managers and contractors made incremental decisions under time and political pressure</strong> that resulted in <strong>integration QA being squeezed out</strong> of the schedule.</p>
</blockquote>
<a href="https://www.cbc.ca/news/world/obamacare-website-glitches-linked-to-canadian-it-firm-1.1958948">Jay Carney, Lorne Gorber</a>
</body>
</html>



<html>
<body>
<!--StartFragment--><h2 data-start="356" data-end="398"><span class="_fadeIn_m1hgl_8">🏦 </span><span class="_fadeIn_m1hgl_8">Subprime </span><span class="_fadeIn_m1hgl_8">Mortgage </span><span class="_fadeIn_m1hgl_8">Crisis (</span><span class="_fadeIn_m1hgl_8">2007–</span><span class="_fadeIn_m1hgl_8">2008)</span></h2>
<ul data-start="399" data-end="989">
<li data-start="399" data-end="430">
<p data-start="401" data-end="430"><strong data-start="401" data-end="412"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Banking, </span><span class="_fadeIn_m1hgl_8">finance.</span></p>
</li>
<li data-start="431" data-end="596">
<p data-start="433" data-end="596"><strong data-start="433" data-end="448"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Analogy:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Risk </span><span class="_fadeIn_m1hgl_8">assessment </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">due </span><span class="_fadeIn_m1hgl_8">diligence (</span><span class="_fadeIn_m1hgl_8">the “</span><span class="_fadeIn_m1hgl_8">QA” </span><span class="_fadeIn_m1hgl_8">of </span><span class="_fadeIn_m1hgl_8">finance) </span><span class="_fadeIn_m1hgl_8">were </span><span class="_fadeIn_m1hgl_8">weakened </span><span class="_fadeIn_m1hgl_8">or </span><span class="_fadeIn_m1hgl_8">streamlined </span><span class="_fadeIn_m1hgl_8">under </span><span class="_fadeIn_m1hgl_8">pressure </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">grow </span><span class="_fadeIn_m1hgl_8">loan </span><span class="_fadeIn_m1hgl_8">portfolios </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">securitize </span><span class="_fadeIn_m1hgl_8">rapidly.</span></p>
</li>
<li data-start="597" data-end="762">
<p data-start="599" data-end="762"><strong data-start="599" data-end="617"><span class="_fadeIn_m1hgl_8">Well-</span><span class="_fadeIn_m1hgl_8">intended?</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Many </span><span class="_fadeIn_m1hgl_8">institutions </span><span class="_fadeIn_m1hgl_8">sincerely </span><span class="_fadeIn_m1hgl_8">believed </span><span class="_fadeIn_m1hgl_8">models </span><span class="_fadeIn_m1hgl_8">were </span><span class="_fadeIn_m1hgl_8">robust. </span><span class="_fadeIn_m1hgl_8">QA-</span><span class="_fadeIn_m1hgl_8">type </span><span class="_fadeIn_m1hgl_8">functions (</span><span class="_fadeIn_m1hgl_8">credit </span><span class="_fadeIn_m1hgl_8">checks, </span><span class="_fadeIn_m1hgl_8">loan </span><span class="_fadeIn_m1hgl_8">documentation) </span><span class="_fadeIn_m1hgl_8">were </span><span class="_fadeIn_m1hgl_8">bypassed </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">maintain </span><span class="_fadeIn_m1hgl_8">volume.</span></p>
</li>
<li data-start="763" data-end="851">
<p data-start="765" data-end="851"><strong data-start="765" data-end="778"><span class="_fadeIn_m1hgl_8">Backfire:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Collapse </span><span class="_fadeIn_m1hgl_8">of </span><span class="_fadeIn_m1hgl_8">Lehman </span><span class="_fadeIn_m1hgl_8">Brothers, $</span><span class="_fadeIn_m1hgl_8">700B </span><span class="_fadeIn_m1hgl_8">bailout (</span><span class="_fadeIn_m1hgl_8">TARP), </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">global </span><span class="_fadeIn_m1hgl_8">recession.</span></p>
</li>
<li data-start="852" data-end="989">
<p data-start="854" data-end="989"><strong data-start="854" data-end="865"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Most </span><span class="_fadeIn_m1hgl_8">actors </span><span class="_fadeIn_m1hgl_8">operated </span><span class="_fadeIn_m1hgl_8">within </span><span class="_fadeIn_m1hgl_8">incentives </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">norms, </span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">maliciously—</span><span class="_fadeIn_m1hgl_8">making </span><span class="_fadeIn_m1hgl_8">it </span><span class="_fadeIn_m1hgl_8">a </span><span class="_fadeIn_m1hgl_8">systemic </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">erosion </span><span class="_fadeIn_m1hgl_8">rather </span><span class="_fadeIn_m1hgl_8">than </span><span class="_fadeIn_m1hgl_8">a </span><span class="_fadeIn_m1hgl_8">conspiracy.</span></p>
</li>
</ul>
<hr data-start="991" data-end="994">
<p data-start="996" data-end="1072"><span class="_fadeIn_m1hgl_8">Now, </span><span class="_fadeIn_m1hgl_8">here </span><span class="_fadeIn_m1hgl_8">are </span><strong data-start="1010" data-end="1041"><span class="_fadeIn_m1hgl_8">examples </span><span class="_fadeIn_m1hgl_8">from </span><span class="_fadeIn_m1hgl_8">other </span><span class="_fadeIn_m1hgl_8">sectors</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">with </span><span class="_fadeIn_m1hgl_8">the </span><span class="_fadeIn_m1hgl_8">same </span><span class="_fadeIn_m1hgl_8">characteristics:</span></p>
<hr data-start="1074" data-end="1077">
<h2 data-start="1079" data-end="1135"><span class="_fadeIn_m1hgl_8">1. </span><strong data-start="1085" data-end="1135"><span class="_fadeIn_m1hgl_8">Software: </span><span class="_fadeIn_m1hgl_8">Knight </span><span class="_fadeIn_m1hgl_8">Capital </span><span class="_fadeIn_m1hgl_8">Trading </span><span class="_fadeIn_m1hgl_8">Glitch (</span><span class="_fadeIn_m1hgl_8">2012)</span></strong></h2>
<ul data-start="1136" data-end="1569">
<li data-start="1136" data-end="1173">
<p data-start="1138" data-end="1173"><strong data-start="1138" data-end="1149"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">High-</span><span class="_fadeIn_m1hgl_8">frequency </span><span class="_fadeIn_m1hgl_8">trading.</span></p>
</li>
<li data-start="1174" data-end="1285">
<p data-start="1176" data-end="1285"><strong data-start="1176" data-end="1194"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Cut/</span><span class="_fadeIn_m1hgl_8">Change:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">A </span><span class="_fadeIn_m1hgl_8">new </span><span class="_fadeIn_m1hgl_8">software </span><span class="_fadeIn_m1hgl_8">release </span><span class="_fadeIn_m1hgl_8">activated </span><span class="_fadeIn_m1hgl_8">obsolete </span><span class="_fadeIn_m1hgl_8">code </span><span class="_fadeIn_m1hgl_8">that </span><span class="_fadeIn_m1hgl_8">executed </span><span class="_fadeIn_m1hgl_8">millions </span><span class="_fadeIn_m1hgl_8">of </span><span class="_fadeIn_m1hgl_8">erroneous </span><span class="_fadeIn_m1hgl_8">trades.</span></p>
</li>
<li data-start="1286" data-end="1387">
<p data-start="1288" data-end="1387"><strong data-start="1288" data-end="1298"><span class="_fadeIn_m1hgl_8">Cause:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Lack </span><span class="_fadeIn_m1hgl_8">of </span><span class="_fadeIn_m1hgl_8">thorough </span><span class="_fadeIn_m1hgl_8">testing </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">rollback </span><span class="_fadeIn_m1hgl_8">procedures </span><span class="_fadeIn_m1hgl_8">under </span><span class="_fadeIn_m1hgl_8">high-</span><span class="_fadeIn_m1hgl_8">pressure, </span><span class="_fadeIn_m1hgl_8">fast-</span><span class="_fadeIn_m1hgl_8">deploy </span><span class="_fadeIn_m1hgl_8">norms.</span></p>
</li>
<li data-start="1388" data-end="1472">
<p data-start="1390" data-end="1472"><strong data-start="1390" data-end="1401"><span class="_fadeIn_m1hgl_8">Impact:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Loss </span><span class="_fadeIn_m1hgl_8">of $</span><span class="_fadeIn_m1hgl_8">440 </span><span class="_fadeIn_m1hgl_8">million </span><span class="_fadeIn_m1hgl_8">in </span><span class="_fadeIn_m1hgl_8">45 </span><span class="_fadeIn_m1hgl_8">minutes; </span><span class="_fadeIn_m1hgl_8">company </span><span class="_fadeIn_m1hgl_8">nearly </span><span class="_fadeIn_m1hgl_8">bankrupt </span><span class="_fadeIn_m1hgl_8">overnight.</span></p>
</li>
<li data-start="1473" data-end="1569">
<p data-start="1475" data-end="1569"><strong data-start="1475" data-end="1486"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Not </span><span class="_fadeIn_m1hgl_8">malicious—</span><span class="_fadeIn_m1hgl_8">just </span><span class="_fadeIn_m1hgl_8">poor </span><span class="_fadeIn_m1hgl_8">deployment </span><span class="_fadeIn_m1hgl_8">controls </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">oversight </span><span class="_fadeIn_m1hgl_8">under </span><span class="_fadeIn_m1hgl_8">speed </span><span class="_fadeIn_m1hgl_8">pressure.</span></p>
</li>
</ul>
<hr data-start="1571" data-end="1574">
<h2 data-start="1576" data-end="1632"><span class="_fadeIn_m1hgl_8">2. </span><strong data-start="1582" data-end="1632"><span class="_fadeIn_m1hgl_8">Software: </span><span class="_fadeIn_m1hgl_8">Healthcare.</span><span class="_fadeIn_m1hgl_8">gov </span><span class="_fadeIn_m1hgl_8">Launch </span><span class="_fadeIn_m1hgl_8">Failure (</span><span class="_fadeIn_m1hgl_8">2013)</span></strong></h2>
<ul data-start="1633" data-end="2043">
<li data-start="1633" data-end="1677">
<p data-start="1635" data-end="1677"><strong data-start="1635" data-end="1646"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Government </span><span class="_fadeIn_m1hgl_8">software/</span><span class="_fadeIn_m1hgl_8">insurance.</span></p>
</li>
<li data-start="1678" data-end="1768">
<p data-start="1680" data-end="1768"><strong data-start="1680" data-end="1698"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Cut/</span><span class="_fadeIn_m1hgl_8">Change:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Rushed </span><span class="_fadeIn_m1hgl_8">timeline </span><span class="_fadeIn_m1hgl_8">led </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">inadequate </span><span class="_fadeIn_m1hgl_8">end-</span><span class="_fadeIn_m1hgl_8">to-</span><span class="_fadeIn_m1hgl_8">end </span><span class="_fadeIn_m1hgl_8">testing </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">integration.</span></p>
</li>
<li data-start="1769" data-end="1856">
<p data-start="1771" data-end="1856"><strong data-start="1771" data-end="1781"><span class="_fadeIn_m1hgl_8">Cause:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Multiple </span><span class="_fadeIn_m1hgl_8">vendors, </span><span class="_fadeIn_m1hgl_8">siloed </span><span class="_fadeIn_m1hgl_8">development, </span><span class="_fadeIn_m1hgl_8">no </span><span class="_fadeIn_m1hgl_8">full-</span><span class="_fadeIn_m1hgl_8">system </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">until </span><span class="_fadeIn_m1hgl_8">launch </span><span class="_fadeIn_m1hgl_8">week.</span></p>
</li>
<li data-start="1857" data-end="1950">
<p data-start="1859" data-end="1950"><strong data-start="1859" data-end="1870"><span class="_fadeIn_m1hgl_8">Impact:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Embarrassing </span><span class="_fadeIn_m1hgl_8">launch </span><span class="_fadeIn_m1hgl_8">with </span><span class="_fadeIn_m1hgl_8">system </span><span class="_fadeIn_m1hgl_8">crashes, </span><span class="_fadeIn_m1hgl_8">public </span><span class="_fadeIn_m1hgl_8">frustration, </span><span class="_fadeIn_m1hgl_8">political </span><span class="_fadeIn_m1hgl_8">fallout.</span></p>
</li>
<li data-start="1951" data-end="2043">
<p data-start="1953" data-end="2043"><strong data-start="1953" data-end="1964"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Well-</span><span class="_fadeIn_m1hgl_8">intended </span><span class="_fadeIn_m1hgl_8">launch </span><span class="_fadeIn_m1hgl_8">schedule </span><span class="_fadeIn_m1hgl_8">for </span><span class="_fadeIn_m1hgl_8">ACA </span><span class="_fadeIn_m1hgl_8">rollout; </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">was </span><span class="_fadeIn_m1hgl_8">sacrificed </span><span class="_fadeIn_m1hgl_8">for </span><span class="_fadeIn_m1hgl_8">deadline.</span></p>
</li>
</ul>
<hr data-start="2045" data-end="2048">
<h2 data-start="2050" data-end="2109"><span class="_fadeIn_m1hgl_8">3. </span><strong data-start="2056" data-end="2109"><span class="_fadeIn_m1hgl_8">Banking: </span><span class="_fadeIn_m1hgl_8">Wells </span><span class="_fadeIn_m1hgl_8">Fargo </span><span class="_fadeIn_m1hgl_8">Fake </span><span class="_fadeIn_m1hgl_8">Accounts </span><span class="_fadeIn_m1hgl_8">Scandal (</span><span class="_fadeIn_m1hgl_8">2016)</span></strong></h2>
<ul data-start="2110" data-end="2525">
<li data-start="2110" data-end="2139">
<p data-start="2112" data-end="2139"><strong data-start="2112" data-end="2123"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Retail </span><span class="_fadeIn_m1hgl_8">banking.</span></p>
</li>
<li data-start="2140" data-end="2223">
<p data-start="2142" data-end="2223"><strong data-start="2142" data-end="2160"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Cut/</span><span class="_fadeIn_m1hgl_8">Change:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Overemphasis </span><span class="_fadeIn_m1hgl_8">on </span><span class="_fadeIn_m1hgl_8">sales </span><span class="_fadeIn_m1hgl_8">quotas </span><span class="_fadeIn_m1hgl_8">led </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">ignored </span><span class="_fadeIn_m1hgl_8">internal </span><span class="_fadeIn_m1hgl_8">controls.</span></p>
</li>
<li data-start="2224" data-end="2307">
<p data-start="2226" data-end="2307"><strong data-start="2226" data-end="2236"><span class="_fadeIn_m1hgl_8">Cause:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">audit </span><span class="_fadeIn_m1hgl_8">flags </span><span class="_fadeIn_m1hgl_8">were </span><span class="_fadeIn_m1hgl_8">deprioritized </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">maintain </span><span class="_fadeIn_m1hgl_8">performance </span><span class="_fadeIn_m1hgl_8">metrics.</span></p>
</li>
<li data-start="2308" data-end="2375">
<p data-start="2310" data-end="2375"><strong data-start="2310" data-end="2321"><span class="_fadeIn_m1hgl_8">Impact:</span></strong><span class="_fadeIn_m1hgl_8"> $</span><span class="_fadeIn_m1hgl_8">3B </span><span class="_fadeIn_m1hgl_8">settlement, </span><span class="_fadeIn_m1hgl_8">massive </span><span class="_fadeIn_m1hgl_8">layoffs, </span><span class="_fadeIn_m1hgl_8">reputational </span><span class="_fadeIn_m1hgl_8">damage.</span></p>
</li>
<li data-start="2376" data-end="2525">
<p data-start="2378" data-end="2525"><strong data-start="2378" data-end="2389"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Cultural </span><span class="_fadeIn_m1hgl_8">misalignment, </span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">fraud </span><span class="_fadeIn_m1hgl_8">per </span><span class="_fadeIn_m1hgl_8">se—</span><span class="_fadeIn_m1hgl_8">staff </span><span class="_fadeIn_m1hgl_8">were </span><span class="_fadeIn_m1hgl_8">under </span><span class="_fadeIn_m1hgl_8">pressure, </span><span class="_fadeIn_m1hgl_8">but </span><span class="_fadeIn_m1hgl_8">many </span><span class="_fadeIn_m1hgl_8">internal </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">issues </span><span class="_fadeIn_m1hgl_8">were </span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">suppressed, </span><span class="_fadeIn_m1hgl_8">just </span><span class="_fadeIn_m1hgl_8">deprioritized.</span></p>
</li>
</ul>
<hr data-start="2527" data-end="2530">
<h2 data-start="2532" data-end="2586"><span class="_fadeIn_m1hgl_8">4. </span><strong data-start="2538" data-end="2586"><span class="_fadeIn_m1hgl_8">Insurance: </span><span class="_fadeIn_m1hgl_8">AIG </span><span class="_fadeIn_m1hgl_8">Risk </span><span class="_fadeIn_m1hgl_8">Modeling </span><span class="_fadeIn_m1hgl_8">Failures (</span><span class="_fadeIn_m1hgl_8">2008)</span></strong></h2>
<ul data-start="2587" data-end="2991">
<li data-start="2587" data-end="2623">
<p data-start="2589" data-end="2623"><strong data-start="2589" data-end="2600"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Insurance/</span><span class="_fadeIn_m1hgl_8">derivatives.</span></p>
</li>
<li data-start="2624" data-end="2745">
<p data-start="2626" data-end="2745"><strong data-start="2626" data-end="2644"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Cut/</span><span class="_fadeIn_m1hgl_8">Change:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Underestimated </span><span class="_fadeIn_m1hgl_8">credit </span><span class="_fadeIn_m1hgl_8">default </span><span class="_fadeIn_m1hgl_8">swap (</span><span class="_fadeIn_m1hgl_8">CDS) </span><span class="_fadeIn_m1hgl_8">risks; </span><span class="_fadeIn_m1hgl_8">risk </span><span class="_fadeIn_m1hgl_8">models </span><span class="_fadeIn_m1hgl_8">failed </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">account </span><span class="_fadeIn_m1hgl_8">for </span><span class="_fadeIn_m1hgl_8">systemic </span><span class="_fadeIn_m1hgl_8">collapse.</span></p>
</li>
<li data-start="2746" data-end="2829">
<p data-start="2748" data-end="2829"><strong data-start="2748" data-end="2758"><span class="_fadeIn_m1hgl_8">Cause:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">in </span><span class="_fadeIn_m1hgl_8">risk </span><span class="_fadeIn_m1hgl_8">modeling </span><span class="_fadeIn_m1hgl_8">focused </span><span class="_fadeIn_m1hgl_8">on </span><span class="_fadeIn_m1hgl_8">localized </span><span class="_fadeIn_m1hgl_8">events, </span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">systemic </span><span class="_fadeIn_m1hgl_8">failure.</span></p>
</li>
<li data-start="2830" data-end="2893">
<p data-start="2832" data-end="2893"><strong data-start="2832" data-end="2843"><span class="_fadeIn_m1hgl_8">Impact:</span></strong><span class="_fadeIn_m1hgl_8"> $</span><span class="_fadeIn_m1hgl_8">180B </span><span class="_fadeIn_m1hgl_8">bailout; </span><span class="_fadeIn_m1hgl_8">collapse </span><span class="_fadeIn_m1hgl_8">of </span><span class="_fadeIn_m1hgl_8">global </span><span class="_fadeIn_m1hgl_8">credit </span><span class="_fadeIn_m1hgl_8">markets.</span></p>
</li>
<li data-start="2894" data-end="2991">
<p data-start="2896" data-end="2991"><strong data-start="2896" data-end="2907"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Sincere </span><span class="_fadeIn_m1hgl_8">belief </span><span class="_fadeIn_m1hgl_8">in </span><span class="_fadeIn_m1hgl_8">model </span><span class="_fadeIn_m1hgl_8">accuracy—</span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">malicious, </span><span class="_fadeIn_m1hgl_8">just </span><span class="_fadeIn_m1hgl_8">overly </span><span class="_fadeIn_m1hgl_8">optimistic </span><span class="_fadeIn_m1hgl_8">assumptions.</span></p>
</li>
</ul>
<hr data-start="2993" data-end="2996">
<h2 data-start="2998" data-end="3047"><span class="_fadeIn_m1hgl_8">5. </span><strong data-start="3004" data-end="3047"><span class="_fadeIn_m1hgl_8">Stock </span><span class="_fadeIn_m1hgl_8">Trading: </span><span class="_fadeIn_m1hgl_8">Robinhood </span><span class="_fadeIn_m1hgl_8">Outages (</span><span class="_fadeIn_m1hgl_8">2020)</span></strong></h2>
<ul data-start="3048" data-end="3442">
<li data-start="3048" data-end="3086">
<p data-start="3050" data-end="3086"><strong data-start="3050" data-end="3061"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Retail </span><span class="_fadeIn_m1hgl_8">trading </span><span class="_fadeIn_m1hgl_8">platform.</span></p>
</li>
<li data-start="3087" data-end="3193">
<p data-start="3089" data-end="3193"><strong data-start="3089" data-end="3107"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Cut/</span><span class="_fadeIn_m1hgl_8">Change:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Platform </span><span class="_fadeIn_m1hgl_8">grew </span><span class="_fadeIn_m1hgl_8">rapidly </span><span class="_fadeIn_m1hgl_8">with </span><span class="_fadeIn_m1hgl_8">limited </span><span class="_fadeIn_m1hgl_8">investment </span><span class="_fadeIn_m1hgl_8">in </span><span class="_fadeIn_m1hgl_8">backend </span><span class="_fadeIn_m1hgl_8">scalability </span><span class="_fadeIn_m1hgl_8">or </span><span class="_fadeIn_m1hgl_8">load </span><span class="_fadeIn_m1hgl_8">testing.</span></p>
</li>
<li data-start="3194" data-end="3270">
<p data-start="3196" data-end="3270"><strong data-start="3196" data-end="3206"><span class="_fadeIn_m1hgl_8">Cause:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Infrastructure </span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">prepared </span><span class="_fadeIn_m1hgl_8">for </span><span class="_fadeIn_m1hgl_8">COVID-</span><span class="_fadeIn_m1hgl_8">era </span><span class="_fadeIn_m1hgl_8">surge </span><span class="_fadeIn_m1hgl_8">in </span><span class="_fadeIn_m1hgl_8">day </span><span class="_fadeIn_m1hgl_8">trading.</span></p>
</li>
<li data-start="3271" data-end="3359">
<p data-start="3273" data-end="3359"><strong data-start="3273" data-end="3284"><span class="_fadeIn_m1hgl_8">Impact:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Outages </span><span class="_fadeIn_m1hgl_8">during </span><span class="_fadeIn_m1hgl_8">critical </span><span class="_fadeIn_m1hgl_8">trading </span><span class="_fadeIn_m1hgl_8">days; </span><span class="_fadeIn_m1hgl_8">lawsuits </span><span class="_fadeIn_m1hgl_8">from </span><span class="_fadeIn_m1hgl_8">users </span><span class="_fadeIn_m1hgl_8">unable </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">trade.</span></p>
</li>
<li data-start="3360" data-end="3442">
<p data-start="3362" data-end="3442"><strong data-start="3362" data-end="3373"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Focus </span><span class="_fadeIn_m1hgl_8">was </span><span class="_fadeIn_m1hgl_8">on </span><span class="_fadeIn_m1hgl_8">scaling </span><span class="_fadeIn_m1hgl_8">user </span><span class="_fadeIn_m1hgl_8">base, </span><span class="_fadeIn_m1hgl_8">not </span><span class="_fadeIn_m1hgl_8">malicious—</span><span class="_fadeIn_m1hgl_8">just </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">deprioritized.</span></p>
</li>
</ul>
<hr data-start="3444" data-end="3447">
<h2 data-start="3449" data-end="3520"><span class="_fadeIn_m1hgl_8">6. </span><strong data-start="3455" data-end="3520"><span class="_fadeIn_m1hgl_8">Shipbuilding: </span><span class="_fadeIn_m1hgl_8">Littoral </span><span class="_fadeIn_m1hgl_8">Combat </span><span class="_fadeIn_m1hgl_8">Ship (</span><span class="_fadeIn_m1hgl_8">LCS) </span><span class="_fadeIn_m1hgl_8">Failures – </span><span class="_fadeIn_m1hgl_8">U.</span><span class="_fadeIn_m1hgl_8">S. </span><span class="_fadeIn_m1hgl_8">Navy</span></strong></h2>
<ul data-start="3521" data-end="3912">
<li data-start="3521" data-end="3563">
<p data-start="3523" data-end="3563"><strong data-start="3523" data-end="3534"><span class="_fadeIn_m1hgl_8">Sector:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Naval/</span><span class="_fadeIn_m1hgl_8">defense </span><span class="_fadeIn_m1hgl_8">manufacturing.</span></p>
</li>
<li data-start="3564" data-end="3675">
<p data-start="3566" data-end="3675"><strong data-start="3566" data-end="3584"><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">Cut/</span><span class="_fadeIn_m1hgl_8">Change:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Design-</span><span class="_fadeIn_m1hgl_8">to-</span><span class="_fadeIn_m1hgl_8">cost </span><span class="_fadeIn_m1hgl_8">approach </span><span class="_fadeIn_m1hgl_8">reduced </span><span class="_fadeIn_m1hgl_8">upfront </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">on </span><span class="_fadeIn_m1hgl_8">flexibility, </span><span class="_fadeIn_m1hgl_8">survivability, </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">maintenance.</span></p>
</li>
<li data-start="3676" data-end="3745">
<p data-start="3678" data-end="3745"><strong data-start="3678" data-end="3688"><span class="_fadeIn_m1hgl_8">Cause:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Navy </span><span class="_fadeIn_m1hgl_8">emphasized </span><span class="_fadeIn_m1hgl_8">affordability </span><span class="_fadeIn_m1hgl_8">and </span><span class="_fadeIn_m1hgl_8">speed </span><span class="_fadeIn_m1hgl_8">over </span><span class="_fadeIn_m1hgl_8">robustness.</span></p>
</li>
<li data-start="3746" data-end="3830">
<p data-start="3748" data-end="3830"><strong data-start="3748" data-end="3759"><span class="_fadeIn_m1hgl_8">Impact:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Poor </span><span class="_fadeIn_m1hgl_8">reliability, </span><span class="_fadeIn_m1hgl_8">limited </span><span class="_fadeIn_m1hgl_8">combat </span><span class="_fadeIn_m1hgl_8">effectiveness, </span><span class="_fadeIn_m1hgl_8">early </span><span class="_fadeIn_m1hgl_8">decommissioning.</span></p>
</li>
<li data-start="3831" data-end="3912">
<p data-start="3833" data-end="3912"><strong data-start="3833" data-end="3844"><span class="_fadeIn_m1hgl_8">Intent:</span></strong><span class="_fadeIn_m1hgl_8"> </span><span class="_fadeIn_m1hgl_8">Aimed </span><span class="_fadeIn_m1hgl_8">to </span><span class="_fadeIn_m1hgl_8">innovate </span><span class="_fadeIn_m1hgl_8">on </span><span class="_fadeIn_m1hgl_8">budget, </span><span class="_fadeIn_m1hgl_8">but </span><span class="_fadeIn_m1hgl_8">QA </span><span class="_fadeIn_m1hgl_8">shortfalls </span><span class="_fadeIn_m1hgl_8">compromised </span><span class="_fadeIn_m1hgl_8">mission.</span></p>
</li>
</ul>

</body>
</html>

## Factory Floor to Cloud Core: How Mass Production Evolved into Plug‑and‑Play Systems


A large, highly resourced Quality‑Assurance (QA) organization, by itself, does not guarantee a superior product. True quality is engineered into the design; QA’s role is to verify, not to create excellence.

Over the past two decades, the software industry has been transformed. Modern applications are assembled from pre‑built components rather than coded entirely from scratch. Defect backlogs of thousands of bugs are no longer the norm; defects are fewer but can still be catastrophic.

Despite this modular landscape, project teams have grown even larger than they were in the 1980s, while the volume of repetitive, manual QA work has fallen sharply—much of it now automated. What remains unchanged is QA’s fundamental purpose: to reduce the total cost of delivery and protect business value. That mission continues to align squarely with the corporate objective of maximizing shareholder returns.

Accordingly, QA skill sets must be redefined and re‑engineered to match today’s technologies and delivery models, focusing on proactive design assurance, intelligent automation, and risk‑based validation rather than traditional defect triage alone.

## Why teams are growing in size? Is it really cheaper?





<html>

<head>


</head>

<body lang=EN-US style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>Team size in large&#8209;scale software
and systems&#8209;integration projects keeps growing—even though today’s
solutions are assembled from existing components rather than hand&#8209;coded
line&#8209;by&#8209;line—because the <b>nature of the work has changed, not
disappeared</b>. Five structural forces drive this trend:</span></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Driver</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Why
   it enlarges modern integration teams</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Systems
  complexity has moved “up the stack.”</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>In the 1980s a
  project team wrote and debugged a single monolithic codebase.&#8239;Today
  they must orchestrate dozens of cloud services, APIs, vendor platforms, data
  pipelines, security layers, and compliance controls. The code volume may be
  lower, but the <b>architectural surface area</b> is far larger, demanding
  more specialized roles.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Explosion of
  specialization.</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Where one
  “programmer” once handled everything, modern delivery involves cloud
  engineers, SREs, DevOps, security architects, data scientists, UX
  researchers, privacy officers, FinOps analysts, and domain SMEs. Each
  specialty optimizes a narrow slice of the value chain.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Regulatory and
  contractual obligations.</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Financial,
  health&#8209;care, and critical&#8209;infrastructure sectors now impose
  stringent cybersecurity, privacy, audit, and reporting requirements. Meeting
  them adds governance, risk, and compliance (GRC) staff who did not exist in
  the 1980s.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Agile / DevOps
  at scale.</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Short release
  cycles require multiple parallel feature teams, each cross&#8209;functional.
  Headcount rises because work is <b>split for speed</b> rather than serialized
  for economy.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Globalization
  and vendor management.</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Integrators now
  coordinate near&#8209;shore/off&#8209;shore vendors, SaaS providers, and open&#8209;source
  communities. Managing contracts, SLAs, and integration touch&#8209;points
  introduces product&#8209;owner, vendor&#8209;management, and integration&#8209;architecture
  roles.</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span lang=FR-CA>&nbsp;</span></p>
</div>
</body>
</html>

<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">

</head>

<body lang=EN-US style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Can Six</span></b><b><span
style='font-size:13.5pt;font-family:"Arial",sans-serif'>&#8239;</span></b><b><span
style='font-size:13.5pt;font-family:"Times New Roman",serif'>Sigma Work in an
Agile, Sub&#8209;System&#8209;Oriented Software World?</span></b></p>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>Yes—but only when it is adapted, not
transplanted.</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'><br>
Six&#8239;Sigma’s statistical&#8209;process&#8209;control roots came from
repetitive, stable manufacturing lines. Modern Agile software delivery is
exploratory, fast&#8209;changing, and largely intangible. The two mind&#8209;sets
can coexist if you treat Six&#8239;Sigma as a <i>toolkit for reducing variation</i>
in the <i>right</i> parts of the lifecycle rather than a heavyweight governance
overlay.</span></p>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif'>Where Six&#8239;Sigma <i>Adds</i> Value in
Agile Sub&#8209;System Construction</span></b></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Agile
   Context</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Six&#8239;Sigma
   Contribution</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Why
   It Fits</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Reusable
  service/API teams</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Define “defect
  opportunities” per interface call, measure DPMO, run DMAIC cycles</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Service
  contracts are stable enough to benefit from statistical baselining.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>CI/CD pipelines</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Process
  capability studies on build, test, and deploy steps</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Pipeline
  failures are repetitive events; reducing variation cuts lead time and rework.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Incident &amp;
  problem management (DevOps)</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Root&#8209;cause
  analysis with 5&#8239;Whys, Fishbone, and FMEA</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Turns reactive
  firefighting into data&#8209;driven prevention.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Automated
  regression test suites</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Design of
  Experiments (DOE) to optimize test coverage vs. runtime</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Moves beyond
  anecdotal test trimming to quantifiable risk reduction.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Customer&#8209;facing
  KPIs (e.g., page&#8209;load times)</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Statistical
  process control charts</span></b><span style='font-size:12.0pt;font-family:
  "Times New Roman",serif'> on latency, error rates, SLO breaches</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Provides an
  early&#8209;warning system that complements Agile’s fast feedback loops.</span></p>
  </td>
 </tr>
</table>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif'>Where Six&#8239;Sigma <i>Doesn’t</i> Fit</span></b></p>

<ol start=1 type=1>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Emergent design spikes or prototypes</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'> – Variation
     is expected; statistical control stifles creativity.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Story&#8209;level estimation and
     prioritization</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
     – Lean/Agile flow metrics (cycle time, WIP) are lighter and faster.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Rapid A/B experimentation</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'> – Hypothesis&#8209;driven
     development already embeds its own statistical rigor.</span></li>
</ol>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif'>Adapting Six&#8239;Sigma for Agile Teams</span></b></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Classic
   Six&#8239;Sigma</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Agile&#8209;Friendly
   Reframe</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Lengthy DMAIC
  projects (3&#8209;6&#8239;months)</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Time&#8209;boxed
  “DMAIC&#8209;lite” sprints</span></b><span style='font-size:12.0pt;
  font-family:"Times New Roman",serif'> (1&#8209;2&#8239;weeks) focused on a
  single pipeline bottleneck.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Black Belt
  hierarchies</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Embedded “data
  coach”</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
  role inside each feature team; knowledge is shared, not centralized.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Heavy toll&#8209;gate
  reviews</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Continuous
  metrics dashboards</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
  tied to Definition of Done/Ready.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Cost&#8209;of&#8209;quality
  business cases</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Value&#8209;stream
  mapping</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
  that shows impact on lead time, customer satisfaction, and cloud spend.</span></p>
  </td>
 </tr>
</table>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Practical Implementation Steps</span></b></p>

<ol start=1 type=1>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Start with the pipeline</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>: map the
     steps from code commit to production; collect baseline defect and wait&#8209;time
     data.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Pick one pain point</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'> (e.g., flaky
     tests). Run a micro&#8209;DMAIC: <i>Define</i> failure, <i>Measure</i>
     frequency, <i>Analyze</i> root cause, <i>Improve</i> with targeted fixes, <i>Control</i>
     via dashboards.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Automate data capture</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'> so charts
     update every build; manual spreadsheets kill agility.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Coach, don’t police</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>: position
     Six&#8239;Sigma tools as enablers that free developers from firefighting.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Iterate</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>: treat each
     completed cycle as a retrospective; feed lessons into backlog grooming.</span></li>
</ol>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:18.0pt;
font-family:"Times New Roman",serif'>Bottom Line</span></b></p>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>Six&#8239;Sigma is <b>applicable but not
plug&#8209;and&#8209;play</b>. When you:</span></p>

<ul type=disc>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Target repeatable, high&#8209;volume
     activities</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
     (pipelines, APIs, incident patterns)</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Shrink the cycles to match Agile
     cadences</span></b></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Embed statistical thinking inside
     DevOps automation</span></b></li>
</ul>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>…you get the best of both worlds: <b>Agile
speed with Six&#8239;Sigma rigor</b>—delivering subsystems that are fast to
ship <i>and</i> measurably reliable.</span></p>

<p class=MsoNormal><span lang=FR-CA>&nbsp;</span></p>

</div>

</body>

</html>


<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">


</head>

<body lang=EN-US style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Which test&#8209;process frameworks matter
most in banking &amp; other highly regulated IT?</span></b></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Framework</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Typical
   adoption in banking / finance</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Why
   it fits (or doesn’t)</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>CMMI&#8209;DEV</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Very common</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'> among large
  system&#8209;integrators that build or maintain core banking, payments, and
  trading platforms. Tier&#8209;1 banks often require vendors to hold at least <b>CMMI
  Level&#8239;3</b> certification.</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>• Covers the <i>entire</i>
  SDLC—including verification &amp; validation, risk,&#8239;and supplier
  management—aligning with regulatory expectations for traceability and
  governance (e.g., FFIEC, EBA, MAS).• Recognized by auditors and global
  regulators as evidence of “sound development practices.”</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>TMMi</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Growing use</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'> in banks and
  insurance carriers—especially where QA is a distinct enterprise function or
  shared service.</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>• Focuses
  exclusively on the maturity of the <b>test</b> process, complementing DevOps
  and agile transformations.• Maps cleanly onto CMMI structures, so firms
  already at CMMI&nbsp;Level&#8239;3–5 adopt TMMi to deepen test governance
  without re&#8209;engineering the whole SDLC model.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>TPI&#8239;Next</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Selective use</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'> in large
  European banks and global insurers for targeted test&#8209;process tune&#8209;ups
  or RFP benchmarks.</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>• Key&#8209;area
  scorecards allow a bank to improve <i>one</i> weak spot (e.g., environment
  management, test data) without committing to a multi&#8209;year maturity
  program.• Less heavyweight than TMMi, but still carries industry
  recognition—particularly in Dutch, German, and Nordic financial firms where
  Sogeti (TPI’s steward) has a strong footprint.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>STEP</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Occasional</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>—mostly in
  organizations that emphasize <i>risk&#8209;based</i> test design (e.g., life&#8209;insurance
  actuarial systems, health&#8209;care claims engines).</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>• Strong on
  structured test&#8209;case derivation and traceability to risk scenarios,•
  But narrower in scope and with fewer certified assessors, so adoption tends
  to be team&#8209;level rather than enterprise&#8209;wide.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>CTP</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Rare</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'> in banking
  today. Useful for quick diagnostics but seldom mandated by regulators or
  RFPs.</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>• Lightweight
  questionnaire is good for a pilot gap&#8209;analysis, yet most Tier&#8209;1
  finance firms prefer a formal model (TMMi or CMMI) that auditors instantly
  recognize.</span></p>
  </td>
 </tr>
</table>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>Sector&#8209;specific observations</span></b></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Sector</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Frameworks
   most often cited by delivery teams &amp; RFPs</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Notes</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Retail &amp;
  Corporate Banking</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>CMMI&#8209;DEV,
  TMMi</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Core&#8209;banking
  replacements, payments rails, ISO&#8239;20022 migrations—regulators expect
  documented SDLC &amp; test maturity.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Capital Markets
  / Trading</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>CMMI&#8209;DEV,
  targeted TPI&#8239;Next areas</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Ultra&#8209;low&#8209;latency
  and high&#8209;risk systems drive intense focus on environment control and
  automation KPIs; firms cherry&#8209;pick TPI&#8239;Next “Automation” and
  “Performance” key areas.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Insurance (Life
  &amp; P&amp;C)</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>TPI&#8239;Next,
  TMMi, STEP</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Policy&#8209;admin
  vendors often market TPI&#8239;Next scores; actuarial model changes favor
  STEP’s risk&#8209;based derivations.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Health&#8209;care
  IT (HIPAA, NHS, etc.)</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>TMMi, STEP</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Compliance and
  patient safety push for deep defect&#8209;prevention/traceability (TMMi) plus
  risk&#8209;centric design (STEP).</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>FinTech &amp;
  Digital&#8209;only banks</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Lean TMMi
  mappings, ISO&#8239;/&#8239;IEC&#8239;29119, DevOps metrics</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Start&#8209;ups
  avoid heavy CMMI audits but still align with TMMi practices, using automated
  dashboards as evidence.</span></p>
  </td>
 </tr>
</table>

<div class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
line-height:normal'><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>

<hr size=2 width="100%" align=center>

</span></div>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>Bottom line</span></b></p>

<ol start=1 type=1>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>If you need one enterprise&#8209;grade
     framework for a banking IT RFP, choose&#8239;CMMI&#8209;DEV</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>—it’s the
     most universally recognized by both regulators and procurement teams.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Layer TMMi on top</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'> when the
     focus is specifically on elevating <b>testing</b> maturity without re&#8209;boiling
     the whole SDLC.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>Use TPI&#8239;Next or STEP tactically</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>—ideal for
     specific improvement projects or regions where those models have local
     traction.</span></li>
 <li class=MsoNormal style='line-height:normal'><b><span style='font-size:12.0pt;
     font-family:"Times New Roman",serif'>CTP is mainly a quick&#8209;scan tool</span></b><span
     style='font-size:12.0pt;font-family:"Times New Roman",serif'>; it rarely
     appears in contractual or regulatory language for modern financial&#8209;services
     projects.</span></li>
</ol>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>Implementing any of these models
successfully still depends on integrating their practices with continuous&#8209;delivery
tooling and agile governance—key expectations in today’s banking industry.</span></p>

<p class=MsoNormal><span lang=FR-CA>&nbsp;</span></p>

</div>
</body>
</html>


<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">
</head>

<body lang=EN-US link="#467886" vlink="#96607D" style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>There’s nothing branded “B&#8209;13
certification,” but several Canadian and global programs now map their content
to</span><span style='font-size:12.0pt;font-family:"Arial",sans-serif'>&#8239;</span><span
style='font-size:12.0pt;font-family:"Times New Roman",serif'>OSFI</span><span
style='font-size:12.0pt;font-family:"Arial",sans-serif'>&#8239;</span><span
style='font-size:12.0pt;font-family:"Times New Roman",serif'>Guideline</span><span
style='font-size:12.0pt;font-family:"Arial",sans-serif'>&#8239;</span><span
style='font-size:12.0pt;font-family:"Times New Roman",serif'>B&#8209;13 because
FRFIs need staff who can prove competence in its six pillars (governance, ops,
cyber, third&#8209;party, resilience, reporting). Good options:</span></p>

<p class=MsoNormal style='line-height:normal'><b><span style='font-size:13.5pt;
font-family:"Times New Roman",serif'>1. Short professional certificates
(fastest route)</span></b></p>

<table class=MsoNormalTable border=0 cellspacing=3 cellpadding=0>
 <thead>
  <tr>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Provider</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Credential</span></b></p>
   </td>
   <td style='padding:.75pt .75pt .75pt .75pt'>
   <p class=MsoNormal align=center style='margin-bottom:0in;text-align:center;
   line-height:normal'><b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>Why
   it fits B&#8209;13</span></b></p>
   </td>
  </tr>
 </thead>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>ISACA</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'> (Toronto + <a
  href="https://ca.linkedin.com/company/isaca-ottawa-valley-chapter">Ottawa
  chapter</a>s)</span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'><a
  href="https://www.isaca.org/credentialing/csx-p">CSX&#8209;P (Cybersecurity
  Practitioner)</a></span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
  or <a
  href="https://www.sans.org/mlp/online-cybersecurity-training-community/?utm_source=Google&amp;utm_source=Google&amp;utm_medium=CPC&amp;utm_medium=CPC&amp;utm_content=15756617971-140265050108-572574055168&amp;utm_content=15756617971-140265050108-572574055168&amp;utm_term=study%20for%20cyber%20security&amp;utm_term=study%20for%20cyber%20security&amp;utm_campaign=Join_Community&amp;utm_type=Global_Campaign&amp;utm_goal=Community_Growth&amp;utm_rDetail=NA&amp;gad_source=1&amp;gad_campaignid=15756617971&amp;gclid=Cj0KCQjwiqbBBhCAARIsAJSfZkZmwRyfzo7gCtVR0bsDgyTcJg5MpFbLYeb2r05vEZX2JzJiMKPRTAcaAlnqEALw_wcB">the
  shorter</a> <b><a
  href="https://www.isaca.org/credentialing/it-risk-fundamentals-certificate">IT
  Risk Fundamentals Cert.</a></b></span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Modules
  reference OSFI B&#8209;13, plus COBIT &amp; NIST; strong on governance, risk,
  and ops.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>(ISC)²</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>CC (<a
  href="https://www.isc2.org/certifications/cc">Certified in Cybersecurity</a>)</span></b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'> + <b><a
  href="https://www.itgovernance.co.uk/blog/the-8-cissp-domains-explained">CISSP<span
  style='font-weight:normal'> domains</span></a></b></span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Widely recognized;
  training partners in Canada explicitly cross&#8209;walk the eight CISSP
  domains to B&#8209;13 controls.</span></p>
  </td>
 </tr>
 <tr>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Global
  Association of Risk Professionals (GARP)</span></b></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><b><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Foundations in
  Operational Risk</span></b><span style='font-size:12.0pt;font-family:"Times New Roman",serif'>
  <a href="https://www.garp.org/frm">micro&#8209;certificate</a>(FOR)  or even <a
  href="https://www.garp.org/scr">SCR</a></span></p>
  </td>
  <td style='padding:.75pt .75pt .75pt .75pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:12.0pt;font-family:"Times New Roman",serif'>Canadian banks
  use it to demonstrate staff awareness of B&#8209;13 Sections&#8239;2
  &amp;&#8239;5 (tech ops &amp; resilience).</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='line-height:normal'><span style='font-size:12.0pt;
font-family:"Times New Roman",serif'>Most run 3&#8209; to&#8239;5&#8209;day
bootcamps or self&#8209;paced online modules and give you a completion
certificate you can show OSFI examiners.</span></p>

<p class=MsoNormal><span lang=FR-CA>&nbsp;</span></p>

</div>

</body>

</html>
