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
* Ph.D, RWTH Aachen University 2026 (expected)
* M.Sc. in Information Technology and Computer Engineering,  RWTH Aachen University, 2020
* Dipl. Ing., Ecole Centrale de Lyon, 2020.
* B. Sc. General Mathematics, Université Claude Bernard Lyon 1, France, 2016

Work experience
======
* Since Jan. 2021: Research and Teaching Assistant
  * RWTH Aachen University
  * Topic:
  * Supervisor: Prof. Anke Schmeink, Prof. Yulin Hu

* Jul. - Dec. 2020: Research Engineer
  * Univ. Paris-Saclay, CentraleSupelec, CVN, Inria-Opis
  * Topic:
  * Supervisor: Emilie Chouzenoux, Laurent Duval


Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

For a complete list, see my [Publications page](/publications/).

<!-- 
<h3>Journal Articles</h3>
<ol>
{% for post in site.publications reversed %}
  {% if post.category == 'manuscripts' %}
    <li>
      {{ post.citation }}
      {% if post.paperurl or post.preprint or post.github %}
        <br>
        {% if post.paperurl %}<a href="{{ post.paperurl }}">[Paper]</a>{% endif %}
        {% if post.preprint %}<a href="{{ post.preprint }}">[Preprint]</a>{% endif %}
        {% if post.github %}<a href="{{ post.github }}">[Code]</a>{% endif %}
      {% endif %}
    </li>
  {% endif %}
{% endfor %}
</ol>

<h3>Conference Papers</h3>
<ol>
{% for post in site.publications reversed %}
  {% if post.category == 'conferences' %}
    <li>
      {{ post.citation }}
      {% if post.paperurl or post.preprint or post.github %}
        <br>
        {% if post.paperurl %}<a href="{{ post.paperurl }}">[Paper]</a>{% endif %}
        {% if post.preprint %}<a href="{{ post.preprint }}">[Preprint]</a>{% endif %}
        {% if post.github %}<a href="{{ post.github }}">[Code]</a>{% endif %}
      {% endif %}
    </li>
  {% endif %}
{% endfor %}
</ol> -->
  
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
  
Service and leadership
======
* XXX
