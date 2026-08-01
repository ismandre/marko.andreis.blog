---
layout: page
title: Books
---

Notes and thoughts on books I've read.

---

{% assign books_posts = site.posts | where: "category", "books" %}
{% if books_posts.size > 0 %}
<ul class="post-list">
  {% for post in books_posts %}
    {% include post-list-item.html %}
  {% endfor %}
</ul>
{% else %}
<p><em>No book notes yet. Check back soon!</em></p>
{% endif %}
