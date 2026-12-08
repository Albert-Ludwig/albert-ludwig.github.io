---
title: Johnson Haoran Ji
description: "Johnson Haoran Ji is a Mechatronics Engineering undergraduate at McMaster University working on robotics and autonomous systems."
permalink: /
hide_title: true
---

<div class="profile-intro">
  <div class="profile-banner">
    <div class="profile-banner__bar" aria-hidden="true"></div>
    <div class="profile-banner__body">
      <div>
        <h1 class="page__title profile-name">Albert Ludwig</h1>
        <p class="profile-role">{{ site.author.bio | escape }} @ {{ site.author.employer | escape }}</p>
      </div>
      <div class="profile-subway" aria-hidden="true">
        <div class="profile-subway__train">
          <div class="profile-subway__car">
            <span class="profile-subway__window"></span>
            <span class="profile-subway__door"></span>
            <span class="profile-subway__window"></span>
          </div>
          <div class="profile-subway__car profile-subway__car--front">
            <span class="profile-subway__window"></span>
            <span class="profile-subway__door"></span>
            <span class="profile-subway__window"></span>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="profile-summary">
    <p>I am Johnson, a robotics researcher focused on using control and optimization to develop autonomous robotic systems. My recent research explores combining Gaussian processes with autonomous robots for planning, model updating, and sampling in open outdoor environments to reconstruct temperature fields.</p>
    <p>I welcome discussions and would be happy to connect on LinkedIn!</p>
    <p>Contact: <a href="mailto:johnsonji0602@gmail.com">johnsonji0602@gmail.com</a>
      {% if site.author.linkedin %}
        · <a href="https://www.linkedin.com/in/{{ site.author.linkedin | escape }}">LinkedIn</a>
      {% endif %}
    </p>
    <div class="profile-actions">
      <a class="primary-link" href="{{ '/research/' | relative_url }}">Explore my research</a>
      <a href="{{ '/cv/' | relative_url }}">View my CV</a>
      {% if site.author.github %}
        <a href="https://github.com/{{ site.author.github | escape }}">GitHub</a>
      {% endif %}
    </div>
  </div>
</div>

<section class="content-section" aria-labelledby="research-interests">
  <h2 id="research-interests">Research interests</h2>
  {% include academic/research-interests.html %}
</section>

{% assign manuscript = site.publications | where: 'featured', true | first %}
{% if manuscript %}
<section class="content-section" aria-labelledby="featured-manuscript">
  <h2 id="featured-manuscript">Featured manuscript</h2>
  <div class="manuscript-preview">
    <p class="entry-meta">{{ manuscript.venue | escape }} · {{ manuscript.review_status | escape }}</p>
    <a href="{{ manuscript.url | relative_url }}">{{ manuscript.title | escape }}</a>
  </div>
</section>
{% endif %}
