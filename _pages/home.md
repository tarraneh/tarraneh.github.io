---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>



 I am an Associate Scientist for the North American ALMA Science Center at the National Radio Astronomy Observatory. My research focuses on a broad range of astrophysical transients, from fast radio bursts (FRBs) to superluminous supernovae and tidal disruption events. I'm particularly interested in studying the radio properties of these sources to answer key questions about their progenitors, outflows, and environments. I am also a member of several scientific collaborations, including the <a href="https://sites.google.com/ucolick.org/f-4/our-team" target="_blank">Fast and Fortunate for FRB Follow-up (F4) collaboration</a>, <a href="https://chime-experiment.ca/en">CHIME/FRB</a>, and <a href="https://cmb-s4.org/">CMB-S4</a>.

    <p>These days, I'm especially interested in understanding FRB progenitors through studies of their host galaxies and persistent radio counterparts, and thinking about millimeter transient detection with next generation CMB surveys.</p>


{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

