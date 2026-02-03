# CLAUDE.md - AI Assistant Guide for Webjeda Cards

This document provides comprehensive guidance for AI assistants working with the Webjeda Cards codebase.

## Project Overview

**Webjeda Cards** is a responsive, Bootstrap-based Jekyll theme designed for portfolios, photography blogs, and general-purpose blogs. It features a clean card-based layout for presenting content in an organized, visually appealing manner.

### Key Features
- Card-based post layout using Bootstrap panels in a 3-column grid
- Responsive design (mobile, tablet, desktop)
- Built-in pagination (6 posts per page)
- SEO optimization via jekyll-seo-tag
- Disqus comment integration
- Google Analytics support
- Contact form via SimpleForm
- RSS feed generation
- Social media integration (Facebook, Twitter, GitHub, Quora)

## Directory Structure

```
/home/user/cards/
├── _config.yml           # Jekyll configuration (site settings, plugins)
├── _layouts/             # Page templates
│   ├── default.html      # Base HTML structure
│   ├── page.html         # Static page layout
│   ├── post.html         # Blog post layout with sidebar
│   └── compress.html     # HTML minification layout
├── _includes/            # Reusable template partials
│   ├── head.html         # Meta tags, CSS, SEO
│   ├── header.html       # Navigation bar
│   ├── footer.html       # Footer with social links
│   ├── sidebar.html      # Post sidebar (featured image, recent posts)
│   ├── analytics.html    # Google Analytics script
│   ├── disqus.html       # Disqus comments
│   └── fb-script.html    # Facebook SDK
├── _sass/                # SCSS stylesheets
│   ├── _bootstrap-readable.scss  # Bootstrap theme customization
│   ├── _layout.scss      # Custom layout styles
│   ├── _syntax-highlighting.scss # Code highlighting
│   └── _custom.scss      # Additional custom styles
├── _posts/               # Blog post content (Markdown)
├── css/                  # Compiled CSS references
├── images/               # Static images and icons
├── js/                   # JavaScript (Bootstrap)
├── about.md              # About page
├── contact.md            # Contact form page
├── index.html            # Homepage with paginated cards
├── feed.xml              # RSS feed template
└── README.md             # Installation guide
```

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Jekyll 3.x | Static site generator |
| Bootstrap 3 | Frontend CSS framework |
| SASS/SCSS | CSS preprocessing |
| Kramdown | Markdown processor |
| jQuery 1.12.2 | JavaScript library |
| Liquid | Templating language |

### Plugins
- `jekyll-paginate` - Pagination for post listings
- `jekyll-seo-tag` - Automatic SEO meta tag generation

### External Services
- Google Analytics - Page tracking
- Disqus - Comment system
- SimpleForm - Contact form processing
- Facebook SDK - Social widgets

## Development Workflow

### Local Development

```bash
# Install dependencies (requires Ruby and Bundler)
bundle install

# Start development server with auto-regeneration
jekyll serve

# Build static site for production
jekyll build
```

The development server runs at `http://localhost:4000/cards/`

### Build Output
- Generated site outputs to `_site/` directory (gitignored)
- SASS compiles to minified CSS (`sass.style: compressed`)
- HTML is minified via the compress.html layout

### Git Workflow
- **master branch** - Main development branch
- **gh-pages branch** - GitHub Pages hosting (auto-generated)
- Make changes to master, create pull requests
- Never commit directly to gh-pages

## Key Configuration (`_config.yml`)

### Important Settings
```yaml
baseurl: "/cards"          # URL subpath for GitHub Pages
url: "http://webjeda.com"  # Base hostname
paginate: 6                # Posts per page on homepage
permalink: /:title/        # URL structure for posts
default-image: webjeda-logo-big.jpg  # Fallback featured image
```

### Integration Tokens (Update for Your Site)
- `analytics` - Google Analytics tracking ID
- `disqus-shortname` - Disqus site shortname
- `fb-app-id` - Facebook App ID
- Social media URLs under `facebook`, `twitter`, `github`, `quora`

## Content Creation

### Creating Blog Posts

Posts go in `_posts/` with filename format: `YYYY-MM-DD-post-title.markdown`

**Required Front Matter:**
```yaml
---
layout: post
title: "Your Post Title"
date: 2024-01-15 10:00:00 +0000
categories: category1 category2
img: image-name.png  # Optional: featured image (from /images/)
---
```

If `img` is omitted, `site.default-image` is used.

### Creating Static Pages

Add `.md` files to root with front matter:
```yaml
---
layout: page
title: "Page Title"
permalink: /custom-url/
---
```

### Image Guidelines
- Store images in `/images/` directory
- Featured images: recommended 500x250 pixels
- Reference in posts via `img:` front matter field
- Access in templates: `{{ site.baseurl }}/images/filename.png`

## Template Conventions

### Liquid Variables
| Variable | Description |
|----------|-------------|
| `site.baseurl` | URL subpath ("/cards") |
| `site.title` | Site name |
| `site.default-image` | Fallback featured image |
| `site.analytics` | Google Analytics ID |
| `page.title` | Current page title |
| `post.img` | Post's featured image filename |
| `paginator` | Pagination object for index.html |

### Layout Inheritance
```
compress.html (HTML minification)
  └── default.html (base structure)
        ├── page.html (static pages)
        └── post.html (blog posts with sidebar)
```

### Common Include Files
- `{% include head.html %}` - Meta tags and CSS
- `{% include header.html %}` - Navigation bar
- `{% include footer.html %}` - Footer content
- `{% include sidebar.html %}` - Post sidebar
- `{% include disqus.html %}` - Comments section

## Styling Guidelines

### SCSS Files
- `_bootstrap-readable.scss` - Bootstrap Readable theme (customize colors here)
- `_layout.scss` - Card layout, spacing utilities, custom components
- `_syntax-highlighting.scss` - Code block styling
- `_custom.scss` - Add custom styles here

### Key CSS Classes
| Class | Purpose |
|-------|---------|
| `.pack` | Flexbox container for card grid |
| `.card` | Individual card wrapper |
| `.panel` | Bootstrap panel (card component) |
| `.mt10`, `.mt20`, `.mt50` | Margin-top utilities |
| `.social` | Social link styling |
| `.recent` | Recent posts sidebar box |

### Responsive Breakpoints
- Mobile: < 600px (`$on-palm`)
- Tablet/Laptop: 600-800px (`$on-laptop`)
- Desktop: > 800px

## Common Tasks

### Change Posts Per Page
Edit `_config.yml`:
```yaml
paginate: 6  # Adjust number as needed
```

### Add Social Media Link
1. Add SVG icon to `/images/`
2. Add URL to `_config.yml` under social section
3. Update `_includes/footer.html` with new link

### Modify Navigation
Edit `_includes/header.html` to add/remove navbar items

### Change Site Colors
Edit variables in `_sass/_bootstrap-readable.scss`:
```scss
$brand-primary: #2a7ae2;
$body-bg: #ffffff;
$text-color: #333333;
```

### Add Disqus Comments
1. Set `disqus-shortname` in `_config.yml`
2. Comments automatically appear on post pages

### Configure Google Analytics
Set `analytics` in `_config.yml` to your tracking ID

## Files Modified in Recent Updates

Recent commits have modified:
- `_config.yml` - Pagination changed from 9 to 6
- `_includes/footer.html`, `head.html`, `header.html` - Layout tweaks
- `_layouts/default.html`, `post.html` - Structure updates
- `_sass/_layout.scss` - Styling refinements
- Social icon SVGs - Icon resizing

## Troubleshooting

### Changes Not Appearing
- `_config.yml` requires server restart (stop and run `jekyll serve` again)
- Clear browser cache for CSS changes
- Check `_site/` for generated output

### Build Errors
- Verify front matter YAML syntax (no tabs, proper indentation)
- Check for Liquid syntax errors in templates
- Ensure all includes exist

### Image Not Displaying
- Verify image exists in `/images/`
- Check `img:` field in post front matter matches filename
- Use correct path: `{{ site.baseurl }}/images/filename.png`

## Testing

No automated testing framework exists. Quality assurance is manual:
- Visual inspection via `jekyll serve`
- Browser testing across devices
- Validate HTML/CSS output

## Important Notes for AI Assistants

1. **Always use `site.baseurl`** when generating URLs to ensure GitHub Pages compatibility
2. **Restart server** after editing `_config.yml`
3. **Follow Jekyll naming conventions** for posts (`YYYY-MM-DD-title.md`)
4. **Keep Bootstrap 3 compatibility** - don't use Bootstrap 4/5 classes
5. **Test responsive design** when modifying layouts
6. **Preserve HTML compression** - ensure layouts inherit from `compress.html`
7. **Update both SCSS files** when adding new styles - `_layout.scss` for layout, `_custom.scss` for additions
