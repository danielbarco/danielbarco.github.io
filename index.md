---
layout: default
---

## About Me

I am a PhD candidate in Data Science at the University of Zurich, based at the Centre for Artificial Intelligence at ZHAW. I work on energy-based generative models and deep learning for vision, including reducing radiation exposure in medical imaging (sparse-view CBCT) and detecting malaria on blood smears. My goal is to use data science for social good.

Before my PhD I worked as a Data Scientist at RaiseNow and for the International Committee of the Red Cross. I hold an MSc in Applied Information and Data Science (HSLU), an MSSc in International and European Relations (Linköping University) and a BSc in International Management (ZHAW).

I'm based in {{ site.author.location }}.

<div class="profile-links">
<p>Email: <code>{{ site.author.email }}</code></p>
<p>{% for l in site.author.links %}<a href="{{ l.url }}">{{ l.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% if site.author.docs.size > 0 %}<p>{% for l in site.author.docs %}<a href="{{ l.url | relative_url }}">{{ l.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>{% endif %}
</div>

## News

<div class="news-highlights">
<article class="highlight-item highlight-item--text">
<div class="highlight-copy">
<div class="news-heading">
<h3>Projected Energy Matching accepted at ICLR 2027 <span class="highlight-links">/ <a href="{{ '/projected-energy-matching/' | relative_url }}">Project</a></span></h3>
<time class="news-date" datetime="2026-12">December 2026</time>
</div>
</div>
</article>

<article class="highlight-item highlight-item--text">
<div class="highlight-copy">
<div class="news-heading">
<h3>Awarded a CSCS compute grant</h3>
<time class="news-date" datetime="2026">2026</time>
</div>
<p>GPU time on the Swiss National Supercomputing Centre (CSCS) for scaling energy-based generative models.</p>
</div>
</article>

<article class="highlight-item highlight-item--text">
<div class="highlight-copy">
<div class="news-heading">
<h3>Won the 3 Minute Thesis audience award at UZH <span class="highlight-links">/ <a href="https://www.grc.uzh.ch/en/skills/3MT/3MT-PastWinners.html">Event</a></span></h3>
<time class="news-date" datetime="2023">2023</time>
</div>
<p>Talk on detecting malaria with deep learning.</p>
</div>
</article>
</div>

## Selected Publications

<div class="news-highlights">
<article class="highlight-item highlight-item--paper">
<div class="highlight-copy">
<h3>Projected Energy Matching for Generative 3D Priors</h3>
<p class="highlight-authors"><span class="author-me">Daniel Barco</span>, Michal Balcerak, Suprosanna Shit, Philipp Denzel, Chinmay Prabhakar, Bjoern Menze<sup>†</sup>, Frank-Peter Schilling<sup>†</sup></p>
<p class="author-note"><sup>†</sup> equal advising.</p>
<p class="highlight-links"><strong>ICLR 2027</strong> / <a href="{{ '/projected-energy-matching/' | relative_url }}">Project</a> / <a href="https://openreview.net/pdf?id=tKtFDcetwK">Paper</a> / <a href="https://openreview.net/forum?id=tKtFDcetwK">OpenReview</a></p>
</div>
<a class="highlight-figure" href="{{ '/projected-energy-matching/' | relative_url }}"><img src="{{ '/assets/img/pem-teaser.png' | relative_url }}" alt="A flow teacher's velocity field projected onto a scalar energy landscape"></a>
</article>

<article class="highlight-item highlight-item--paper">
<div class="highlight-copy">
<h3>MInDI-3D: Iterative Deep Learning in 3D for Sparse-View Cone Beam Computed Tomography</h3>
<p class="highlight-authors"><span class="author-me">Daniel Barco</span>, Marc Stadelmann, Martin Oswald, Ivo Herzig, Lukas Lichtensteiger, Pascal Paysan, Igor Peterlik, Michal Walczak, Bjoern Menze, Frank-Peter Schilling</p>
<p class="highlight-links"><strong>IEEE Access 2026</strong> / <a href="https://doi.org/10.1109/access.2026.3652627">Paper</a></p>
</div>
<a class="highlight-figure" href="https://doi.org/10.1109/access.2026.3652627"><img src="{{ '/assets/img/mindi-teaser.jpg' | relative_url }}" alt="Sparse-view CBCT slice, MInDI-3D correction, ground truth and difference map"></a>
</article>

</div>

## Projects

<div class="news-highlights">
<article class="highlight-item highlight-item--paper">
<div class="highlight-copy">
<h3>Malaria Detection Web App</h3>
<p>Deep learning algorithm to detect malaria on blood smears.</p>
<p class="highlight-links"><a href="https://github.com/danielbarco/malariadetection_webapp/tree/main">Code</a></p>
</div>
<a class="highlight-figure" href="https://github.com/danielbarco/malariadetection_webapp/tree/main"><img src="{{ '/assets/img/malaria-detection.gif' | relative_url }}" alt="Malaria detection demo"></a>
</article>

<article class="highlight-item highlight-item--text">
<div class="highlight-copy">
<h3>Master Thesis: Varroa Mite Detection</h3>
<p>Deep learning algorithm to detect varroa mites from screening pages. <span class="highlight-links">/ <a href="https://www.thurgauerzeitung.ch/ostschweiz/frauenfeld/mit-dem-smartphone-gegen-milben-thurgauer-unterstuetzt-zuechter-im-kampf-gegen-das-bienensterben-ld.1240543">Press</a></span></p>
</div>
</article>

<article class="highlight-item highlight-item--text">
<div class="highlight-copy">
<h3>Portrait at HSLU</h3>
<p>Why I chose a PhD in data science. <span class="highlight-links">/ <a href="https://www.hslu.ch/de-ch/wirtschaft/studium/master/applied-information-and-data-science/erfahrungsberichte/berufsbild-doktorand/">Article</a></span></p>
</div>
</article>
</div>
