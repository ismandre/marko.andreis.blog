---
layout: page
title: Experiences
---

Things I've tried, courses I've completed, work experiences, and life reflections.

---

{% assign experiences_posts = site.posts | where: "category", "experiences" %}
{% if experiences_posts.size > 0 %}
<ul class="post-list">
  {% for post in experiences_posts %}
    {% include post-list-item.html %}
  {% endfor %}
</ul>
{% else %}
<p><em>No experiences posts yet. Check back soon!</em></p>
{% endif %}
