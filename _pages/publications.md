---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<style>
.publications-page {
  --publications-accent: #011F5B;
  --publications-rule: rgba(1, 31, 91, .16);
}

.publications-page .publications-intro {
  margin-bottom: 1.5rem;
}

.publications-page .publications-years {
  display: flex;
  flex-wrap: wrap;
  gap: .5rem 1rem;
  margin-bottom: 2rem;
}

.publications-page .publications-year {
  margin: 2.25rem 0 1.25rem;
  padding-bottom: .5rem;
  border-bottom: 1px solid var(--publications-rule);
  color: var(--publications-accent);
  font-size: 1.35em;
  line-height: 1.35;
  scroll-margin-top: 5rem;
}

.publications-page .publications-year:first-of-type {
  margin-top: 0;
}

@media (max-width: 600px) {
  .publications-page .publications-years {
    gap: .5rem .85rem;
  }
}
</style>

{% assign publications = site.publications | sort: "date" | reverse %}
{% assign scholar_url = site.author.googlescholar %}

<div class="publications-page">

  <div class="publications-intro">
    <p>
      My publications span statistical methodology, machine learning and deep learning, and biomedical and clinical applications. 
      My methodological work includes network analysis, longitudinal data analysis, and causal inference, with applications in 
      neuroimaging, aging, and neurodegenerative diseases. Browse the publications below by year.
    </p>

    {% if scholar_url and scholar_url != empty %}
      <p>
        You can also find my work on
        <a href="{{ scholar_url | escape }}">Google Scholar</a>.
      </p>
    {% endif %}
  </div>

  {% if publications.size > 0 %}

    <nav class="publications-years" aria-label="Publication years">
      {% assign previous_nav_year = "" %}

      {% for post in publications %}
        {% assign publication_year = post.date | date: "%Y" %}

        {% if publication_year != previous_nav_year %}
          <a href="#publications-{{ publication_year }}">
            {{ publication_year }}
          </a>
          {% assign previous_nav_year = publication_year %}
        {% endif %}
      {% endfor %}
    </nav>

    {% assign previous_year = "" %}

    {% for post in publications %}
      {% assign publication_year = post.date | date: "%Y" %}

      {% if publication_year != previous_year %}
        <h2
          id="publications-{{ publication_year }}"
          class="publications-year"
        >
          {{ publication_year }}
        </h2>
        {% assign previous_year = publication_year %}
      {% endif %}

      {% include archive-single.html %}
    {% endfor %}

  {% else %}

    <p>Publication details will be added soon.</p>

  {% endif %}

</div>