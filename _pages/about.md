---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

# Personal Profile
I am currently a PhD student at RWTH Aachen University, Germany with the Chair of Information Theory and Data Analytics ([Chair INDA](https://www.inda.rwth-aachen.de/)) since 2021 under the supervision of Prof. Dr.-Ing. [Anke Schmeink](https://www.inda.rwth-aachen.de/cms/inda/die-organisationseinheit/team/~bgmvjw/anke-schmeink/?allou=1&lidx=1) and Prof. Dr.-Ing. [Yulin Hu](https://scholar.google.com/citations?user=vcpbZpcAAAAJ&hl=en).
I received the M.Sc. degree in information technology and computer engineering from RWTH Aachen University, Germany, and the Engineering degree from Ecole Centrale de Lyon, France, in 2020. I also hold a B.Sc. degree in General Mathematics from Université Claude Bernard Lyon 1, France. 

From July to December 2020, I was with Univ. Paris-Saclay, CentraleSupelec, CVN &amp; [Inria-Opis](https://www.inria.fr/en/opis), under the supervision of [Emilie Chouzenoux](https://pages.saclay.inria.fr/emilie.chouzenoux/) and [Laurent Duval](http://www.laurent-duval.eu/) (IFPEN). 
My research interests include optimization for federated learning design in wireless networks, ultra-reliable and low-latency communications, and sparse signal processing.


# Selected Publications
{% assign featured_pubs = site.publications | where: "featured", true | sort: "date" | reverse %}
{% comment %}Set accepted: false on pending papers to place them last; omit it or set true after acceptance.{% endcomment %}
{% assign accepted_pubs = featured_pubs | where_exp: "pub", "pub.accepted != false" %}
{% assign pending_pubs = featured_pubs | where: "accepted", false %}
{% assign featured_pubs = accepted_pubs | concat: pending_pubs %}
<ul>
{% for pub in featured_pubs %}
<li style="font-size: smaller; margin-bottom: 0.25em">{{ pub.citation }}{% if pub.paperurl or pub.preprint or pub.github or pub.poster %}<br>{% if pub.paperurl %}<a href="{{ pub.paperurl }}">[Paper]</a>{% endif %}{% if pub.preprint %}<a href="{{ pub.preprint }}">[Preprint]</a>{% endif %}{% if pub.github %}<a href="{{ pub.github }}">[Code]</a>{% endif %}{% endif %}{% if pub.poster %}<a href="{{ post.poster }}">[Poster]</a>{% endif %}</li>
{% endfor %}
</ul>

See my [Publications page](/publications/) for the complete list.

# Short CV
- **02.2021 - now**: **Research and Teaching Assistant (PhD student)** at RWTH Aachen University, Chair of Information Theory and Data Analytics, Superviser: Prof. Dr.-Ing. [Anke Schmeink](https://www.inda.rwth-aachen.de/cms/inda/die-organisationseinheit/team/~bgmvjw/anke-schmeink/?allou=1&lidx=1) and Prof. Dr.-Ing. [Yulin Hu](https://scholar.google.com/citations?user=vcpbZpcAAAAJ&hl=en).
- **06.2020 - 12.2020**: **Research Engineer** at OPIS Inria (CVN, Centralesupelec), France. Supervisors: [Emilie Chouzenoux](https://pages.saclay.inria.fr/emilie.chouzenoux/) and [Laurent Duval](http://www.laurent-duval.eu/).
- **09.2018 - 06.2020**: **M.Sc. Computer Engineering**,
RWTH Aachen University, Germany,
Thesis: "Multi-Device Low-Latency IoT Networks with Blind Retransmissions in the Finite Blocklength Regime."
- **05.2018 - 09.2018**: **Internship**,
CEA-LIST, France.
Topic: "Mass spectrometry signal processing for analysis of exhaled breath of patients." Supervisor: [Etienne Thévenot](https://scholar.google.com/citations?user=hdVRKokAAAAJ&hl=fr)
- **09.2016 - 06.2020**: French Engineering Grande École Degree (**Master and Bachelor of Engineering**),
Ecole Centrale de Lyon, France.
- **10.2016 - 06.2017**: **B. Sc. General Mathematics**,
Université Claude Bernard Lyon 1, France.
double diplomas program with Ecole Centrale de Lyon.
- **09.2014 - 07.2016**: **Classe préparatoire MPX** (2 years of preparation for French "Grande Ecole" entrance exams, equivalent to first two years of Bachelor studies),
Lycée Henri IV, Paris, France.

# Academic Activities
- Conference Session Chairs:
  - ICC 2025 
  - EuCAP 2024
- Journal Reviewers: 
  - IEEE Journal on Selected Areas on Communication
  - IEEE Transactions on Wireless Communications
  - IEEE Transactions on Communications
  - IEEE Transactions on Signal Processing
  - IEEE Transactions on Mobile Computing
  - IEEE Transactions on Pattern Analysis and Machine Intelligence
  - IEEE Transactions on Vehicular Technology
  - IEEE Transactions on Network Science and Engineering
  - IEEE Transactions on Industrial Informatics
  - IEEE Signal Processing Letter
  - Digital Signal Processing
  - Knowledge-based Systems
  - IEEE Open Journal of Communication Society
  - EURASIP Journal on Communication
- Conferences Reviewers
  - Communication Conferences: IEEE Globecom, IEEE ICC, IEEE WCNC, IEEE PIMRC, IEEE ISWCS, WSA, IEEE Smart Data, IEEE BlackSeaCom, IEEE iThings, IEEE CCNC
  - Signal Processing Conferences: IEEE ICASSP, MLSP
  - Machine Learning Conferences: IJCNN, ACL Rolling Review (2026)
