# Little Chef - GitHub Pages Site

This repository contains the GitHub Pages website for Little Chef, an AI-powered recipe management iOS app.

## Site Structure

- `index.md` - Homepage with app overview and download links
- `privacy.md` - Privacy policy for App Store submission
- `support.md` - Support documentation and FAQ
- `_config.yml` - Jekyll configuration

## Local Development

To run the site locally:

```bash
# Install dependencies
bundle install

# Serve locally
bundle exec jekyll serve
```

Visit `http://localhost:4000/little-chef-pages` to view the site.

## Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the main branch.

**Live Site:** https://lucakaufmann.github.io/little-chef-pages/

## URLs for App Store Submission

- **Privacy Policy:** https://lucakaufmann.github.io/little-chef-pages/privacy/
- **Support URL:** https://lucakaufmann.github.io/little-chef-pages/support/

## Configuration

Update `_config.yml` with:
- Your actual GitHub username in the `url` field
- Your App Store ID when available
- Contact email addresses