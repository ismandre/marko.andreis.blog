# BLOG_PERSONAL_CONFIG.md

This file contains all personal information and configuration for initializing new blog projects based on the no-style-please theme. Use this as a reference when setting up a new blog instance.

---

## Author & Site Metadata

### Basic Information
- **Author Name**: Marko Andreis
- **Email**: ismarkoandre@gmail.com
- **Custom Domain**: https://marko.andreis.blog
- **Language**: en_US
- **Favicon**: logo.png

### Site Description
```
Marko Andreis - Personal blog about software engineering, technology, football, and life experiences. Sharing thoughts on programming, books, and ideas.
```

### About Me (Short Bio)
```
This website is where I share thoughts on what I'm learning, the ideas I care about, and occasionally, reflections on life.

Software engineer, enthusiastic about sports (football in particular) and finances.

I blog because it's fun, not because it pays my rent.
```

---

## Social Media Links

### SEO Social Links (for _config.yml)
```yaml
social:
  name: Marko Andreis
  links:
    - https://www.linkedin.com/in/marko-andreis/
    - https://github.com/ismandre
    - https://goodreads.com/marko-andreis
```

### About Page Social Links
- **LinkedIn**: https://www.linkedin.com/in/marko-andreis/
- **GitHub**: https://github.com/ismandre
- **Goodreads**: https://goodreads.com/marko-andreis

---

## Theme Configuration

### Appearance Settings
```yaml
theme_config:
  appearance: "auto"  # can be "light", "dark" or "auto"
  back_home_text: ".."
  date_format: "%Y-%m-%d"
  show_description: false
  lowercase_titles: true
```

### Baseurl Configuration
```yaml
baseurl: ""  # For custom domain deployment (leave blank)
permalink: /:slug.html
```

**Important**: Keep baseurl as `""` for custom domain deployment. Only change if deploying to GitHub Pages subdirectory.

---

## Navigation Structure

### Main Navigation (_data/nav.yml)
```yaml
- title: About
  url: /about.html

- title: Experiences
  url: /experiences.html

- title: Book Notes
  url: /books.html
```

### Homepage Menu (_data/menu.yml)
```yaml
entries:
  - title: about
    url: about.html

  - title: experiences
    post_list:
      category: experiences
      limit: 5
      show_more: true
      show_more_text: See all experiences...
      show_more_url: experiences.html

  - title: books
    post_list:
      category: books
      limit: 5
      show_more: true
      show_more_text: See all books...
      show_more_url: books.html

  - title: rss
    url: feed.xml
```

---

## Content Categories

### Category Definitions

#### Experiences (experiences.md)
```yaml
---
layout: archive
title: Experiences
which_category: experiences
---

Things I've tried, courses I've completed, work experiences, and life reflections.
```

#### Books (books.md)
```yaml
---
layout: archive
title: Books
which_category: books
---

Notes and thoughts on books I've read.
```

---

## About Page Configuration

### Front Matter
```yaml
---
layout: page
title: About me
description: Hi! Software engineer, reader, and blogger sharing insights on technology, sports and life.
---
```

### Content Structure
1. Opening paragraph about the website
2. Short personal introduction
3. Why I blog statement
4. Pinned image with caption (photo at `/assets/img/about_image.webp`)
5. Social media links section

### About Page Full Content
```markdown
---
layout: page
title: About me
description: Hi! Software engineer, reader, and blogger sharing insights on technology, sports and life.
---

This website is where I share thoughts on what I'm learning, the ideas I care about, and occasionally, reflections on life.

Software engineer, enthusiastic about sports (football in particular) and finances.

I blog because it's fun, not because it pays my rent.

<div class="pinned-image">
  <img src="/assets/img/about_image.webp" alt="Photo taken at Granada, Spain">
  <div class="pinned-image__caption">
    <span>Photo taken in Granada, Spain</span>
  </div>
</div>

---

Follow me on:

<ul class="social-links">
  <li>
    <a href="https://www.linkedin.com/in/marko-andreis/" class="social-icon social-icon--linkedin" aria-label="LinkedIn">{%- include icons/linkedin.svg -%}</a>
  </li>
  <li>
    <a href="https://github.com/ismandre" class="social-icon social-icon--github" aria-label="GitHub">{%- include icons/github.svg -%}</a>
  </li>
  <li>
    <a href="https://goodreads.com/marko-andreis" class="social-icon social-icon--goodreads" aria-label="Goodreads">{%- include icons/goodreads.svg -%}</a>
  </li>
</ul>
```

**Manual Task**: Add personal photo to `/assets/img/about_image.webp`

---

## Featured Posts Configuration

### _data/featured.yml Structure
```yaml
# Featured posts configuration for homepage
# Add or remove posts as needed (3-4 recommended for best layout)
# The slug should match the post filename without the date and .md extension
# Example: for "2026-04-28-zero-to-one-peter-thiel.md" use "zero-to-one-peter-thiel"

posts:
  - slug: "zero-to-one-peter-thiel"
    highlight: "A must-read on building innovative companies that create new things"

  - slug: "the-lean-startup-eric-ries"
    highlight: "Essential insights on building successful startups through validated learning"

  - slug: "finishing-uefa-c-coaching-course"
    highlight: "My journey through football coaching certification and what I learned"

  # Uncomment to add a 4th featured post:
  # - slug: "building-a-second-brain-tiago-forte"
  #   highlight: "How to organize your digital life and unlock your creative potential"
```

**Note**: Update slugs as you create actual posts.

---

## Plugin Configuration

### Required Plugins
```yaml
plugins:
  - jekyll-feed
  - jekyll-seo-tag
  - jekyll-sitemap
  - jektex
```

### JekTeX Configuration (LaTeX Support)
```yaml
jektex:
  cache_dir: ".jektex-cache"
  ignore: ["*.xml"]
  silent: false
  macros:
    - ["\\Q", "\\mathbb{Q}"]
    - ["\\C", "\\mathbb{C}"]
```

**Note**: Add more LaTeX macros as needed for mathematical notation.

---

## Post Writing Guidelines

### Post Front Matter Template
```yaml
---
layout: post
category: experiences  # or "books"
title: "Your Post Title"
date: YYYY-MM-DD
custom_js: []  # optional
---
```

### Available Categories
- `experiences` - Work experiences, courses, life reflections, personal experiments
- `books` - Book notes and thoughts

### Post File Naming
```
_posts/YYYY-MM-DD-title-slug.md
```

---

## Asset Requirements

### Required Images
- `/assets/img/about_image.webp` - Personal photo for About page
- `logo.png` - Favicon (in root directory)

### Optional Assets
- Background textures in `/assets/img/`
- Custom fonts in `/assets/fonts/`
- Icons in `/assets/icons/`

---

## Deployment Configuration

### Custom Domain Setup
1. Set `url: https://marko.andreis.blog` in _config.yml
2. Keep `baseurl: ""` (blank for custom domain)
3. Add CNAME file with domain name for GitHub Pages
4. Configure DNS with domain provider

### GitHub Pages Configuration
- Repository: Public or private (both work)
- Source: Deploy from main/master branch
- Custom domain: Configure in repository settings

---

## Complete _config.yml Template

```yaml
title: Marko Andreis
author: Marko Andreis
email: ismarkoandre@gmail.com
url: https://marko.andreis.blog
baseurl: ""
description: >
  Marko Andreis - Personal blog about software engineering, technology, football, and life experiences. Sharing thoughts on programming, books, and ideas.

social:
  name: Marko Andreis
  links:
    - https://www.linkedin.com/in/marko-andreis/
    - https://github.com/ismandre
    - https://goodreads.com/marko-andreis

lang: en_US

permalink: /:slug.html

favicon: "logo.png"

theme_config:
  appearance: "auto"
  back_home_text: ".."
  date_format: "%Y-%m-%d"
  show_description: false
  lowercase_titles: true

sass:
  style: compressed

plugins:
  - jekyll-feed
  - jekyll-seo-tag
  - jekyll-sitemap
  - jektex

jektex:
  cache_dir: ".jektex-cache"
  ignore: ["*.xml"]
  silent: false
  macros:
    - ["\\Q", "\\mathbb{Q}"]
    - ["\\C", "\\mathbb{C}"]
```

---

## Initialization Checklist

When setting up a new blog instance, perform these tasks:

- [ ] Update `_config.yml` with all metadata from this file
- [ ] Create/update `about.md` with personal bio and social links
- [ ] Update `_data/nav.yml` with navigation structure
- [ ] Update `_data/menu.yml` with homepage menu
- [ ] Create `experiences.md` category page
- [ ] Create `books.md` category page
- [ ] Create `_data/featured.yml` with featured posts structure
- [ ] Add personal photo to `/assets/img/about_image.webp`
- [ ] Add `logo.png` favicon to root directory
- [ ] Verify `baseurl: ""` is set correctly for custom domain
- [ ] Configure CNAME file for GitHub Pages (if using custom domain)
- [ ] Test local build with `bundle exec jekyll serve`
- [ ] Update featured post slugs in `featured.yml` as posts are created

---

## Notes

- This configuration is specific to the no-style-please theme with custom chalkboard aesthetic
- Most settings should work with the base theme, but custom visual features require the theme files
- Keep this file updated as you make changes to your blog structure or preferences
- When migrating to a new theme, review each section for compatibility
