# LeonVision

A modern, concise, and visually stunning theme for Hexo.
![Theme Preview](screenshot.png)

## Features

✨ **Modern Design**
- Clean, minimalist interface with vibrant accent colors
- Glassmorphism effects and smooth animations
- Beautiful gradient accents
- Modern typography using Google Fonts (Inter)

🌓 **Dark Mode**
- Smooth dark/light mode toggle
- Theme preference saved in localStorage
- Optimized colors for both modes

📱 **Fully Responsive**
- Mobile-first design
- Optimized for all screen sizes
- Touch-friendly navigation

🎨 **Rich Features**
- Reading progress indicator
- Table of contents with active highlighting
- Code syntax highlighting with copy button
- Smooth scroll animations
- Lazy image loading
- Social sharing ready

⚡ **Performance**
- Lightweight and fast
- Optimized animations
- Efficient CSS and JavaScript

## Installation

### Method 1: Clone into themes directory

```bash
cd your-hexo-site
git clone https://github.com/yourusername/leonvision.git themes/leonvision
```

Or using npm:

```bash
npm install leonvision
```

### Method 2: Add as submodule

```bash
cd your-hexo-site
git submodule add https://github.com/yourusername/leonvision.git themes/leonvision
```

## Configuration

### Centralized Configuration

The theme uses a centralized configuration file located at the root of your Hexo site:

**`_config.leonvision.yml`**

This file contains all theme-specific settings. Create it in your Hexo site root directory (not in the theme folder).

> **Note**: Hexo automatically merges configurations from `_config.[theme-name].yml` with the theme's default configuration.


### Basic Setup

1. **Theme activation** - Edit your main `_config.yml`:

```yaml
theme: leonvision
```

2. **Theme configuration** - Create or edit `_config.leonvision.yml` in your site root:


```yaml
# Menu items
menu:
  Home: /
  Archives: /archives
  About: /about
  Tags: /tags
  Categories: /categories

# Social links
social:
  GitHub: https://github.com/yourusername
  Twitter: https://twitter.com/yourusername
  Email: mailto:your@email.com

# Appearance
appearance:
  accent_hue: 260        # 0-360
  accent_saturation: 80  # 0-100
  accent_lightness: 60   # 0-100
  dark_mode: true
  default_theme: light   # light or dark

# Mermaid diagram support
mermaid:
  enable: true

# Features
features:
  reading_progress: true   # Reading progress bar
  smooth_scroll: true      # Smooth scrolling
  highlight: true          # Code highlighting
  search: true             # Search functionality
  toc: true                # Table of contents
  share: true              # Share buttons
```

## Customization

### Colors

The theme uses HSL color system for easy customization. Edit the `appearance` section in `_config.yml`:

- `accent_hue`: 0-360 (0=red, 120=green, 240=blue, 260=purple)
- `accent_saturation`: 0-100 (0=gray, 100=vibrant)
- `accent_lightness`: 0-100 (0=black, 50=pure color, 100=white)

### Fonts

Change the Google Font by editing `font.family` in `_config.yml`. The theme will automatically switch when users toggle between light/dark modes.

## Pagination

Pagination settings control how many posts appear per page. These are **Hexo core settings** and must be configured in your main `_config.yml` file (not in the theme config).

### Recommended Settings

For optimal display with this theme's 3x3 grid layout:

```yaml
# In your main _config.yml
index_generator:
  path: ''
  per_page: 9        # 3x3 grid layout
  order_by: '-updated'

per_page: 9          # Global pagination setting
```

### Alternative Layouts

You can adjust based on your preference:
- **9 posts** - 3x3 grid (recommended)
- **6 posts** - 3x2 grid
- **12 posts** - 4x3 grid

> **Note**: These settings are in your site's `_config.yml`, not `_config.leonvision.yml`, because pagination is a site-wide Hexo feature, not a theme-specific setting.

### Layout

The theme supports the following layouts:
- `index` - Homepage with post grid
- `post` - Individual post page
- `page` - Static pages
- `archive` - Archive listing
- `tag` - Tag-filtered posts
- `category` - Category-filtered posts

## Post Front Matter

Enhance your posts with these front matter options:

```yaml
---
title: Your Post Title
date: 2025-11-21
categories:
  - Technology
tags:
  - Hexo
  - Web Development
photos:
  - /images/post-cover.jpg
toc: true  # Enable/disable table of contents for this post
---
```

## Development

```bash
# Install dependencies (if any)
npm install

# Test with Hexo
hexo clean
hexo generate
hexo server
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

MIT License

## Credits

Created by Leon D. Qiu for [Leon Vision](https://leonvision.online)

Powered by [Hexo](https://hexo.io)
