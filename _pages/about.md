---
title: "About"
layout: page
permalink: /about/
---

# About

<div class="section-card">
<div class="pi-card">
<img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="160" height="160">
<div>
<h2 class="pi-name">{{ site.name }}</h2>
<p style="font-style: italic; color: var(--text-secondary);">{{ site.title }}, {{ site.institution }}</p>
<div class="pi-links">
{% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
{% if site.links.cv and site.links.cv != "" %}<a href="{{ site.links.cv | prepend: '/' | relative_url }}" class="icon-link" title="CV" aria-label="CV">{% include icon.html name="cv" %}</a>{% endif %}
{% if site.links.google_scholar and site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if site.links.github and site.links.github != "" %}<a href="{{ site.links.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
{% if site.links.researchgate and site.links.researchgate != "" %}<a href="{{ site.links.researchgate }}" class="icon-link" title="ResearchGate" aria-label="ResearchGate">{% include icon.html name="researchgate" %}</a>{% endif %}
</div>
{% if site.data.pi[0].education %}
<ul style="margin-top: var(--space-4);">
{% for education in site.data.pi[0].education %}
<li>{{ education | replace: "-","&#8211;" }}</li>
{% endfor %}
</ul>
{% endif %}

<p>I received a Bachelor's Degree in Astrophysics from the University of New Mexico in 2015, and my PhD in Astronomy and Astrophysics from Harvard in 2021. I subsequently held a CIERA Postdoctoral Fellowship and a NASA Einstein Fellowship at Northwestern University between 2021 and 2025. Between 2025-2026, I served as Assistant Director of the Center for Interdisciplinary Exploration and Research in Astrophysics (CIERA). In 2026, I joined the National Radio Astronomy Observatory as an Associate Scientist for the North American ALMA Science Center (NAASC). </p>

<p>I’m a desert dweller at heart, hailing from the enchanted mountains of Northern New Mexico. In my time off, I enjoy hiking, karate, and delving into Tolkien lore. </p>

<p style="margin-top: var(--space-4);">Click <a href="{{ '/papers/eftekhari_cv_2026.pdf' | relative_url }}" target="_blank">here</a> for a pdf version of my CV (last updated December 2026).</p>


<div class="about-gallery" markdown="0" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: var(--space-4); margin: var(--space-6) 0;">
<figure style="margin: 0;">
<img src="{{ '/images/about-2.png' | relative_url }}" style="width: 100%; height: auto; border-radius: var(--radius-lg); display: block;" loading="lazy">
</figure>
<figure style="margin: 0;">
<img src="{{ '/images/about-1.png' | relative_url }}" style="width: 100%; height: auto; border-radius: var(--radius-lg); display: block;" loading="lazy">
</figure>
<figure style="margin: 0;">
<img src="{{ '/images/about-3.JPG' | relative_url }}"  style="width: 100%; height: auto; border-radius: var(--radius-lg); display: block;" loading="lazy">
</figure>
</div>

</div>
</div>
</div>



{% if site.data.grants %}
<div class="section-card">
<h3>Grants</h3>
<ul>
{% for grant in site.data.grants %}
<li>{{ grant.name }}</li>
{% endfor %}
</ul>
</div>
{% endif %}

{% if site.data.awards %}
<div class="section-card">
<h3>Awards</h3>
<ul>
{% for award in site.data.awards %}
<li>{{ award.name | replace: "-","&#8211;" }}</li>
{% endfor %}
</ul>
</div>
{% endif %}

{% if site.data.funders %}
<div class="section-card">
<h4>Sponsors</h4>
<div class="sponsor-logos" style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: var(--space-6);">
{% for funder in site.data.funders %}
<a href="{{ funder.url }}" target="_blank"><img src="{{ funder.image | prepend: '/images/' | relative_url }}" alt="Funder logo" style="max-height: 80px; max-width: 200px; border-radius: 0;" loading="lazy"></a>
{% endfor %}
</div>
</div>
{% endif %}
