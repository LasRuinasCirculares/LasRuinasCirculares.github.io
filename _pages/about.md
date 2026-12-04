---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am **Jun Zhang (张俊)**, a master's student at the Chinese Information
Processing Laboratory, Institute of Software, Chinese Academy of Sciences
(ISCAS), advised by **Hongyu Lin** and **Boxi Cao**. I received my bachelor's
degree in Artificial Intelligence from Soochow University.

<div class="research-list">
  <div class="research-item">
    <div class="research-label">Research</div>
    <p>I study the <strong>learning dynamics of LLM post-training</strong>:
    how post-training algorithms shape what a model learns, and how to use
    that understanding to improve the algorithms themselves.</p>
  </div>
  <div class="research-item">
    <div class="research-label">Industry</div>
    <p>At Kuaishou, I am exploring <strong>self-evolving LLM agents</strong>
    that improve from real user interactions, with customer service as the
    testbed.</p>
  </div>
  <div class="research-item">
    <div class="research-label">Earlier</div>
    <p>I worked on temporal reasoning (<a href="/publication/timo/">Timo</a>,
    <a href="/publication/cotemporal-reasoning/">CoTempQA</a>), knowledge
    conflicts (<a href="/publication/conflictbank/">ConflictBank</a>),
    multimodal agentic RL (<a href="/publication/openthinkimg/">OpenThinkIMG</a>),
    and diagnosing large reasoning models
    (<a href="/publication/reasoninglens/">ReasoningLens</a>).</p>
  </div>
</div>

I am always happy to discuss these topics and explore collaborations. Feel
free to reach out by email (<a href="#" class="js-email" data-u="junzhang20030309"
data-d="gmail.com">junzhang20030309 [at] gmail.com</a>) or
<a href="/images/wechat-qr.jpg">WeChat</a>.

## Publications

{% assign publications = site.publications | sort: "date" | reverse %}
<div class="publication-list">
{% for post in publications %}
  {% include archive-single.html heading_tag="h3" %}
{% endfor %}
</div>

## Experience

<div class="career-list">
  <div class="career-item">
    <div class="career-date">Nov. 2026 &ndash; Present</div>
    <div>
      <strong>Kuaishou Technology</strong>
      <span>LLM Research Intern, Foundation Model and Application Team</span>
      <p>Exploring self-evolving LLM agents for customer service, aiming to
      improve user conversion in multi-turn conversations.</p>
    </div>
  </div>
  <div class="career-item">
    <div class="career-date">Sep. 2024 &ndash; Dec. 2024</div>
    <div>
      <strong>Baidu</strong>
      <span>Natural Language Processing Intern</span>
      <p>Data quality improvement and replication experiments for o1-style
      reasoning, including data curation, validation, and reasoning-oriented
      workflows.</p>
    </div>
  </div>
</div>

## Beyond Research

I enjoy running marathons, swimming, and playing badminton.
