# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hitchens is a Jekyll theme designed for long-form writing, inspired by Christopher Hitchens' book "Arguably". This repository serves both as a distributable Ruby gem (`hitchens-theme`) and as a demo Jekyll site showcasing the theme.

## Development Commands

### Local Development
```bash
bundle install                    # Install dependencies
bundle exec jekyll serve          # Start local dev server at http://localhost:4000
```

Note: Changes to `_config.yml` require restarting the Jekyll server.

### Building the Theme
The theme is packaged as a Ruby gem. The gemspec at `hitchens-theme.gemspec` defines:
- Version: 0.8.0
- Runtime dependency: Jekyll ~> 4.0
- Development dependencies: Bundler ~> 2.1, Rake ~> 12.0

## Architecture

### Dual Purpose Structure
This repository has a unique dual purpose:
1. **Gem theme**: Distributable files defined in gemspec include `assets`, `_layouts`, `_includes`, `_sass` directories
2. **Demo site**: The repository root acts as a working Jekyll site to demonstrate the theme

### Layout Hierarchy
- `default.html`: Base layout with HTML structure, head tags, skip navigation, search, menu, and credits
- `home.html`: Extends default, displays paginated post list with masthead on first page
- `post.html`: Extends default, renders individual blog posts with title, content, date, and optional Disqus comments
- `page.html`: Extends default, for static pages

### Key Components

**Navigation** (`_includes/menu.html`):
- Configured via `_data/menu.yml` with title/url pairs
- Appears in masthead and footer when configured
- Falls back to `back-link.html` include when no menu exists

**Pagination** (`jekyll-paginate` plugin):
- Configured in `_config.yml` with `paginate` and `paginate_path`
- Only works on home layout
- Displays "Older/Newer" navigation when total pages > 1

**Post List** (`_includes/post-list-item.html`):
- Controlled by `show_excerpts` setting in `_config.yml`
- Excerpt length controlled by `excerpt_length` (default: 20 words, set to 0 to disable truncation)
- Supports title-less posts (set `title: ""` in front matter)

**Styling** (`_sass/` directory):
- Uses EB Garamond font (included in `assets/fonts/` with OFL license)
- Component-based SCSS: `_article.scss`, `_post-list.scss`, `_menu.scss`, `_syntax-highlighting.scss`, `_footnotes.scss`
- Base styles: `_reset.scss`, `_variables.scss`, `_mixins.scss`, `_font.scss`

### Configuration Options
Beyond standard Jekyll settings, the theme recognizes:
- `hide_credits`: Removes theme attribution from footer
- `hide_search`: Disables DuckDuckGo search integration
- `show_excerpts`: Shows post excerpts on home page
- `excerpt_length`: Words to show in excerpts (0 = no truncation)
- `feed_icon`: Path to icon for JSON feed
- `disqus.shortname`: Enables Disqus comments on posts

### Content Organization
- Posts go in `_posts/` directory
- Static pages (like `about.md`) in root or custom directories
- JSON and XML feeds at root (`feed.json`, `feed.xml`)
