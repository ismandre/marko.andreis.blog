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
  <li>
    <h3>
      <a href="{{ post.url | relative_url }}">
        {{ post.title }}
      </a>
    </h3>
    <time datetime="{{ post.date | date_to_xmlschema }}">
      {{ post.date | date: "%B %-d, %Y" }}
    </time>
  </li>
  {% endfor %}
</ul>
{% else %}
<p><em>No book notes yet. Check back soon!</em></p>
{% endif %}
