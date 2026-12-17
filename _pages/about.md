---
permalink: /
title: "Ruiqi Wang"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<p class="hx-pron">/ Ray-chee Wong /</p>

<div class="hx-intro" markdown="0">

<p>I am a Postdoctoral Research Fellow at the University of Southern California, working with Professor <a href="https://ebiyik.github.io/">Erdem Bıyık</a> in the <a href="https://liralab.usc.edu/">LiRA Lab</a>. I received my Ph.D. from Purdue University, where I worked with Professor <a href="http://www.smart-laboratory.org/group/bcm.html">B.C. Min</a> in the SMART Lab.</p>

<p>My research focuses on <strong>robot learning from humans</strong>. While large-scale pretraining equips robot foundation models with broad capabilities, real-world deployment presents unfamiliar tasks, unforeseen situations, and users with their own expectations. Human feedback enables robots to acquire new skills and understand goals, preferences, and constraints that pretraining alone cannot fully specify.</p>

<p>I develop methods that enable robots to <strong>accumulate and reuse knowledge from multimodal human feedback</strong>, including preferences, language, demonstrations, corrections, and implicit signals.</p>

<details class="hx-details">
<summary>My work mainly asks three questions</summary>

<ul class="hx-questions">
<li><strong>How can robots learn more from less human feedback?</strong> I leverage foundation models and counterfactual reasoning to amplify sparse human feedback into richer supervision, enabling robots to learn beyond the examples people explicitly evaluate.</li>
<li><strong>How can robots capture and generalize human intent?</strong> I develop reward learning methods that attribute trajectory-level judgments to specific behaviors, capture diverse and even conflicting preferences across heterogeneous crowds, and uncover reusable structure that transfers across tasks, users, and embodiments.</li>
<li><strong>How can robots align their behavior with human intent?</strong> I study how learned models of human intent can guide reinforcement learning, policy fine-tuning, in-context adaptation, and agentic decision-making. My goal is to enable efficient and continual personalization while preserving existing capabilities, task performance, and safety.</li>
</ul>
</details>

<p>My long-term vision is to build robots that learn from all of us, understand each of us, and become easier to teach with every interaction.</p>

</div>

<section class="hx-section" markdown="0">
  <h2 class="hx-h2">News</h2>
  <div class="hx-news">
    <ul>
      {%- for n in site.data.news %}
      <li><span class="hx-date">{{ n.date }}</span><span>{{ n.text }}</span></li>
      {%- endfor %}
    </ul>
  </div>
</section>

<section class="hx-section" markdown="0">
  <h2 class="hx-h2">Selected Publications</h2>
  {%- assign all_pubs = site.data.publications | where_exp: "p", "p.hidden != true" %}
  <p class="hx-note">† Equal contribution · § Work I mentored · <a class="hx-plain" href="/Publications/"><strong>See all {{ all_pubs.size }} publications →</strong></a></p>
  {%- assign selected = site.data.publications | where_exp: "p", "p.selected" | where_exp: "p", "p.hidden != true" | sort: "selected" %}
  <div class="hx-publist">
    {%- for p in selected %}
    {% include pub-entry.html pub=p summary=true %}
    {%- endfor %}
  </div>
</section>

<section class="hx-section hx-service" markdown="0">
  <h2 class="hx-h2">Service</h2>
  <p><strong>Associate Editor</strong>, ICRA 2027 (Robot Learning)</p>
  <p><strong>Outstanding Reviewer</strong>, CoRL 2026</p>
  <p><strong>Reviewer</strong>: NeurIPS, ICLR, CoRL, ICRA, IROS, HRI · IEEE T-CYB, RA-L, T-HMS, ACM THRI</p>
</section>
