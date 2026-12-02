---
title: Deepfakes & Synthetic Media
layout: splash
category: research-directions
order: 5
header:
    # Used as the link-preview image; deepfakes.svg next to it is the editable source.
    overlay_image: /assets/images/research_directions/deepfakes.png
    overlay_css: "background-position&#58; center; background-repeat&#58; no-repeat; background-size&#58; contain"
# Icon shown on the homepage research grid.
home_logo: /assets/images/home/deepfakes.png
excerpt: "Our team builds open datasets, detectors and measurement studies to recognize AI-generated images and to understand how they spread online, so researchers, journalists and the public can trust what they see."
one-liner: "How can we reliably detect realistic AI-generated media, and measure its real impact on online information ecosystems?"

# TODO: confirm which funders support the deepfake work (copied from Politics & Online Media for now).
logos:
  - image: /assets/images/logo/CIFAR.png
    name: CIFAR
  - image: /assets/images/logo/MILA.png
    name: MILA
  - image: /assets/images/logo/IVADO.png
    name: IVADO
  - image: /assets/images/logo/AISI.png
    name: AISI
---

<!-- TODO: draft description; edit with Reihaneh and Emma. -->
Modern image generators produce pictures that people can no longer tell apart from real photographs. Realistic synthetic media can be used to fabricate events, impersonate public figures and harass individuals, and it raises new questions about the authenticity of everything we see online. Yet most detection benchmarks still rely on outdated generators or narrow data, such as single-face crops, and there is little evidence on how deepfakes actually circulate during real-world events.

Our team works on both sides of this problem. We build **open, up-to-date datasets and detectors** that keep pace with the latest generative models, and we use them to **measure how AI-generated content appears and spreads** on social platforms, for example during elections. Our public [Synthetic Media Observatory](https://media-observatory.ai4.institute/) puts this monitoring in the hands of researchers and journalists, with live detector scores and daily briefings in English and French. We also study the harms of synthetic media for individuals, including technology-facilitated gender-based violence.

# Projects

{% include tech-transfer.html category="deepfakes" %}

# Selected Publications

{% include posts-highlighted-publications.html taxonomy="deepfakes" %}

# Team

{% include team-gallery.html authors=site.data.authors research_direction="deepfakes" render_current_role=true %}

# Funding

We acknowledge funding from the Canadian Institute for Advanced Research (CIFAR AI Chair Program), Mila - Quebec AI Institute, IVADO (Institute for Data Valorization), and the UK AI Security Institute (AISI).

{% include logo-grid.html id="logos" %}
