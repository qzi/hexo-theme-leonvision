# Hexo Theme LeonVision - Directory Structure

## Complete File Structure

```
hexo-theme-leonvision/
├── _config.yml                 # Theme configuration
├── README.md                   # Documentation
├── STRUCTURE.md                # This file - directory structure reference
├── layout/
│   ├── layout.ejs             # Base layout template
│   ├── index.ejs              # Homepage with post grid
│   ├── post.ejs               # Individual post page
│   ├── page.ejs               # Static pages
│   ├── archive.ejs            # Archive timeline
│   ├── tag.ejs                # Tag-filtered posts
│   ├── category.ejs           # Category-filtered posts
│   └── _partial/
│       ├── head.ejs           # HTML head with SEO meta tags
│       ├── header.ejs         # Site header & navigation
│       └── footer.ejs         # Site footer with social links
├── source/
│   ├── css/
│   │   ├── style.css          # Main stylesheet (~900 lines)
│   │   └── extra.css          # Additional styles (copy button, scroll to top)
│   └── js/
│       └── main.js            # Interactive features (~300 lines)
```

## File Descriptions

### Configuration

| File | Lines | Purpose |
|------|-------|---------|
| `_config.yml` | ~70 | Theme configuration (menu, social, appearance, features) |
| `README.md` | ~200 | Installation and usage documentation |
| `STRUCTURE.md` | - | This directory structure reference |

### Layout Templates

| File | Lines | Purpose |
|------|-------|---------|
| `layout/layout.ejs` | ~40 | Base HTML structure, includes partials |
| `layout/index.ejs` | ~60 | Homepage with post card grid |
| `layout/post.ejs` | ~60 | Individual post page with TOC |
| `layout/page.ejs` | ~15 | Generic page template |
| `layout/archive.ejs` | ~70 | Timeline-style archive listing |
| `layout/tag.ejs` | ~60 | Tag-filtered post grid |
| `layout/category.ejs` | ~60 | Category-filtered post grid |

### Partial Components

| File | Lines | Purpose |
|------|-------|---------|
| `layout/_partial/head.ejs` | ~45 | HTML head, meta tags, SEO, fonts |
| `layout/_partial/header.ejs` | ~30 | Site header, navigation, mobile menu |
| `layout/_partial/footer.ejs` | ~25 | Site footer, social links, copyright |

### Stylesheets

| File | Lines | Purpose |
|------|-------|---------|
| `source/css/style.css` | ~900 | Main CSS with design system, layouts, components |
| `source/css/extra.css` | ~60 | Additional styles for copy button and scroll to top |

### JavaScript

| File | Lines | Purpose |
|------|-------|---------|
| `source/js/main.js` | ~300 | All interactive features and functionality |

## Total Statistics

- **Total Files**: 17
- **Total Lines of Code**: ~2,170
- **Layout Templates**: 7
- **Partial Components**: 3
- **Stylesheets**: 2
- **JavaScript Files**: 1
- **Configuration Files**: 1
- **Documentation Files**: 3

## File Dependencies

```
layout.ejs
├── _partial/head.ejs
├── _partial/header.ejs
├── body (from other layouts)
└── _partial/footer.ejs

index.ejs → extends layout.ejs
post.ejs → extends layout.ejs
page.ejs → extends layout.ejs
archive.ejs → extends layout.ejs
tag.ejs → extends layout.ejs
category.ejs → extends layout.ejs

head.ejs
├── css/style.css
└── css/extra.css

layout.ejs
└── js/main.js
```

## CSS Structure

The `style.css` file is organized into sections:

1. **CSS Custom Properties** (~80 lines) - Design tokens and variables
2. **Base Styles** (~30 lines) - Reset and base elements
3. **Typography** (~40 lines) - Headings, paragraphs, links
4. **Layout Components** (~30 lines) - Container, main content
5. **Header** (~80 lines) - Site header, navigation, mobile menu
6. **Theme Toggle** (~40 lines) - Dark mode button
7. **Reading Progress** (~10 lines) - Progress bar
8. **Home Page** (~120 lines) - Post cards and grid
9. **Post Page** (~150 lines) - Post layout, content, navigation
10. **Archive Page** (~100 lines) - Timeline layout
11. **Page** (~30 lines) - Generic page styles
12. **Pagination** (~40 lines) - Pagination controls
13. **Footer** (~50 lines) - Footer styles
14. **Responsive** (~60 lines) - Mobile breakpoints
15. **Animations** (~20 lines) - Keyframes and transitions
16. **Utilities** (~20 lines) - Helper classes

## JavaScript Structure

The `main.js` file contains these functions:

1. **initThemeToggle()** - Dark/light mode toggle
2. **initReadingProgress()** - Reading progress bar
3. **initMobileMenu()** - Mobile hamburger menu
4. **initSmoothScroll()** - Smooth anchor scrolling
5. **initTocHighlight()** - TOC active section highlighting
6. **initLazyLoading()** - Image lazy loading
7. **initCodeCopy()** - Code copy buttons
8. **initExternalLinks()** - External link handling
9. **initScrollToTop()** - Scroll to top button
10. **initScrollAnimations()** - Scroll-triggered animations
11. **init()** - Initialize all features

## Asset Requirements

### Required Assets (Not Included)

The theme expects these assets in your Hexo site:

- `/images/favicon.ico` - Site favicon
- Post thumbnails (optional) - Specified in post front matter

### Optional Assets

- Social media icons (can be text links)
- Custom fonts (defaults to Google Fonts)

## Hexo Integration

### Required Hexo Generators

The theme works with these standard Hexo generators:

- `hexo-generator-index` - Homepage
- `hexo-generator-archive` - Archives
- `hexo-generator-category` - Categories
- `hexo-generator-tag` - Tags

### Optional Hexo Plugins

Recommended plugins for enhanced functionality:

- `hexo-generator-feed` - RSS feed
- `hexo-generator-sitemap` - XML sitemap
- `hexo-generator-searchdb` - Local search
- `hexo-word-counter` - Reading time

## Customization Points

### Easy Customization

These can be changed in `_config.yml`:

- Menu items
- Social links
- Accent colors (HSL)
- Font family
- Feature toggles

### Advanced Customization

These require editing source files:

- Layout structure → Edit `.ejs` files
- Styling → Edit `.css` files
- Functionality → Edit `.js` files

## Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid and Flexbox support required
- IntersectionObserver API (with fallback)
- CSS Custom Properties support required
- Backdrop-filter support (graceful degradation)
