---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D in Linguistics (Quantitative Linguistics & Dependency Linguistics), Zhejiang University, 2019-2023
  * Supervisor: Prof. Haitao Liu
* M.A. in Linguistics (Linguistic Typology & Formal Semantics), Shanghai International Studies University, 2016-2019
* Minor in French Language, Tongji University, 2014-2015
* Exchange, National University of Singapore, 2013-2014
* B.E. in Civil Engineering, Tongji University, 2011-2016

Work experience
======
* Since Fall 2023: Postdoctoral Researcher
  * Tongji University
  * Duties includes: Quantitative Textual Measure Design, Identification of Linguistic Biomarkers of Cognitive Impairment
  * Supervisor: Prof. Lihe Huang

* May-July 2023: Visiting Scholar
  * Westlake University
  * Duties included: Machine-Human Languages Discrimination
  * Supervisor: Prof. Yue Zhang
  
Skills
======
* Python
* R
* VBA
* Altmann Fitter

<!--
Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
-->

Service and leadership
======
{% include academic-service.md %}

Academic Innovations
======
* **语言测量学与文本测量学。** 提出语言测量学（glottometrics）与文本测量学（textometrics）的学科理念，构建文本测量的理论框架，为基于连续话语的语言能力测量提供理论与方法基础。
* **不对称关系语法与 Asymgram。** 提出不对称关系语法（Asymmetrency Grammar），用于描写和分析语言结构。开发 Python 包 Asymgram，支持依存树库处理、结构操作与标注方案转换。
* **依存关系组学与语言多组学。** 提出依存关系组学与语言多组学的研究思路，从词汇、句法、语义和话语等层面联合刻画语言特征。开发 Python 包 Textmeasures，支持对大规模语料批量计算文本计量指标。
* **临床认知语言学。** 提出临床认知语言学框架，通过考察文本计量指标与领域通用认知（domain-general cognition）各维度之间的协同关系，实证检验认知语言学的“认知承诺”（Cognitive Commitment）。
* **标注框架分解与句法测量。** 提出分解标注框架的分析方法，考察不同句法分析选择对依存距离、句法复杂度等指标的影响，为提高跨研究比较的透明度与可复现性提供方法依据。
* **Logistic Scaler。** 利用已有的二分类标签拟合逻辑斯蒂函数，将具有一定类别区分度的数值特征映射到 0–1 区间，供后续分类使用。该方法可通过 `liuer.sklearn.preprocessing.LogisticScaler` 调用。
