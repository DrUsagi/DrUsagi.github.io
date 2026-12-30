---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}
{% assign cis_8694 = site.teaching | where: 'url', '/teaching/cis-8694-fall-2026/' | first %}
{% assign agentic_lecture = site.teaching | where: 'url', '/teaching/2025-spring-agentic-ai' | first %}
{% capture single_author %}<span class="publication__badge"><i class="fas fa-user" aria-hidden="true"></i> Single Author</span>{% endcapture %}

<div style="text-align: center; margin-bottom: 2em;">
  <a href="{{ base_path }}/files/2026_Academic_CV.pdf?v={{ site.time | date: '%s' }}" download style="display: inline-block; padding: 10px 20px; background-color: #8B5CF6; color: white; text-decoration: none; border-radius: 5px; font-weight: bold;">
    📄 Download CV (PDF)
  </a>
</div>

Education
======
* **Ph.D. in Business Administration (Information Systems Concentration)**, J. Mack Robinson College of Business, Georgia State University (Atlanta, USA), September 2024 - Dec 2028 (Expected)
* **MBA (Finance and Digital Innovation Focus)**, University of Hong Kong (Hong Kong SAR), September 2021 - December 2023
* **Master of Arts in Statistics (Data Science Focus)**, Columbia University (New York City, USA), September 2013 - February 2015
* **BSc in Statistics**, Sichuan University (Chengdu, China), September 2008 - July 2013

Research Interests
======
{% include research-interests.md %}

Journal Articles
======
* **Shaohui Wang** {{ single_author }}. Hope, Signals, and Silicon: A Game-Theoretic Model of the Pre-Doctoral Academic Labor Market in the Age of AI. *Research Policy* (FT50, ABS 4*), 55(8), 105568, 2026. [https://doi.org/10.1016/j.respol.2026.105568](https://doi.org/10.1016/j.respol.2026.105568)

Working Papers
======
* **Shaohui Wang and Siwei Wang**. Unbundling Control in AI Sourcing: Contractual Rights and Complementary Investment. [Earlier version on SSRN (7253399)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7253399).
  * Under Review
  * Presented at AOM Annual Meeting 2026, Philadelphia, USA (TIM Division)
* **Shaohui Wang** {{ single_author }}. Governing the Peer-Review Commons in the Age of AI.
  * Under Review
* **Shaohui Wang, Xinyu Fu, and Balasubramaniam Ramesh**. The Delegation Efficient Frontier: Evaluating Human-AI Task Allocation. [Earlier version on SSRN (7275801)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7275801).
  * Presented at [WISE 2026](https://wiseconf2026.github.io/), Lisbon, Portugal
* **Shaohui Wang, Xinyu Fu, and Balasubramaniam Ramesh**. Organizing AI Review under Scarce Human Verification.
  * Presented at the ISS-ISR Paper Development Workshop 2026
* **Shaohui Wang** {{ single_author }}. Positive-unlabeled learning without instruments: identified sets for latent-class moments under selected-at-random labeling. [SSRN 6664249](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6664249)
* **Shaohui Wang, Xinyu Fu, and Balasubramaniam Ramesh**. An Accountable Control Layer for Compassionate LLM: A Design Science Approach.
  * Rejected at Information Systems Research, Preparing for Journal Submission

Conference Papers
======
* **Shaohui Wang** {{ single_author }}. [Optimizing Business Forecasting through Human-AI Decision Fusion: A Theoretical Framework and Simulation Study](https://aisel.aisnet.org/icis2025/da_bus/da_bus/3/). *ICIS 2025 Proceedings*, Data Analytics for Business.

Conference Presentations
======
* **Shaohui Wang** {{ single_author }}. The Delegation Efficient Frontier: Evaluating Human-AI Task Allocation. Presented at the [Workshop on Information Systems and Economics (WISE)](https://wiseconf2026.github.io/), 2026, Lisbon, Portugal.
* **Shaohui Wang, Xinyu Fu, and Balasubramaniam Ramesh**. Organizing AI Review under Scarce Human Verification. Presented at the ISS-ISR Paper Development Workshop, 2026, San Francisco, CA, USA.
* **Shaohui Wang** {{ single_author }}. Unbundling Control in AI Sourcing: Contractual Rights and Complementary Investment. Presented at the *Academy of Management Annual Meeting*, 2026, Philadelphia, USA (TIM Division).
* **Shaohui Wang** {{ single_author }}. Optimizing Business Forecasting through Human-AI Decision Fusion: A Theoretical Framework and Simulation Study. Presented at the *International Conference on Information Systems (ICIS)*, 2025, Nashville, USA.

Teaching
======
<ul>
  <li>
    <strong><a href="{{ cis_8694.url | relative_url }}">{{ cis_8694.title }}</a></strong>, {{ cis_8694.term }}. {{ cis_8694.type }}, Georgia State University.<br>
    {{ cis_8694.excerpt | strip_html | strip }}<br>
    Teaching Evaluation: <strong>{{ cis_8694.evaluation }}</strong> · <a href="{{ cis_8694.url | relative_url }}#lecture-slides">Download lecture slides</a>
    {% include student-feedback.html comments=cis_8694.student_feedback %}
  </li>
  <li>
    <strong><a href="{{ agentic_lecture.url | relative_url }}">{{ agentic_lecture.title }}</a></strong>, {{ agentic_lecture.term }}. {{ agentic_lecture.type }}, {{ agentic_lecture.venue }}.
    <a href="{{ agentic_lecture.slidesurl | relative_url }}" download>Download lecture slides</a>
  </li>
</ul>

Services
======
* **Information Systems Research** Ad-hoc reviewer
* **Requirements Engineering** Ad-hoc reviewer
* **ICIS** Ad-hoc reviewer (3 papers) for *International Conference on Information Systems (ICIS) 2026*
* **WITS** Ad-hoc reviewer (2 papers) for *Workshop on Information Technologies and Systems (WITS) 2026*
* **AOM Annual Meeting** Ad-hoc reviewer (6 papers) for *Academy of Management Annual Meeting 2026* (TIM and CTO divisions); moderator for the session "Controlled AI, Ethics, and Corporate Responsibility"
* **AMCIS** Ad-hoc reviewer (3 papers) for *Americas Conference on Information Systems (AMCIS) 2026*
* **ECIS** Ad-hoc reviewer (2 papers) for *European Conference on Information Systems (ECIS) 2026*
* **SAIS** Ad-hoc reviewer (3 papers) for *Southern Association for Information Systems Annual Conference (SAIS) 2026*
* **PACIS** Ad-hoc reviewer (3 papers) for *Pacific Asia Conference on Information Systems (PACIS) 2026*

Professional Experience
======

* **Private Equity Investment Manager**, Gly Capital Management Limited, Geely Automotive Group (HKEX Stock Code: 0175.HK), March 2022 - March 2023, Hong Kong SAR
  * Investment in the primary market, mainly covering investment opportunities in start-up companies within new mobility, including new-energy vehicles, urban air travel, battery technology, and energy storage.

* **Investment Manager**, Group Finance Center in Hong Kong, Zijin Mining Group (HKEX Stock Code: 2899.HK), September 2021 - March 2022, Hong Kong SAR
  * Private equity investment: Actively investment in mining-related upstream and downstream industries, new energy-related, power battery, and hydrogen energy-related industries.

* **Deputy Investment Manager**, Investment Management Department, Guangdong Investment Limited (HKEX Stock Code: 0270.HK), September 2019 - September 2021, Hong Kong SAR
  * Project Investment: Investment opportunity Sourcing and actively participating in investment projects in HK and mainland China.

* **Relationship Manager**, Corporate Banking Department, China CITIC Bank International Limited (HKEX Stock Code: 0998.HK), November 2018 - September 2019, Hong Kong SAR
  * Provide structured financing including loans, cross-border M&A, trade, cash management, treasury, Debt Capital Market Products and other corporate banking products to corporate banking clients.

* **Senior Associate**, Asset Management Department, China CITIC Financial Asset Management Co., Ltd (HKEX Stock Code: 0993.HK), August 2015 - October 2018, Hong Kong SAR
  * Principal investment: Investment opportunity Sourcing; Performing due diligence and financial/operational analysis on a variety of companies/properties in a variety of investment structures (private equity investment, fund, fund of fund, etc.).

Data Analytics Skills
======
* **Programming Languages**: Python (with PyTorch), R, Mathematica, Lean 4
* **Software & Tools**: LaTeX, Excel, PowerPoint, SPSS, SAS, Rapidminer, Tableau
