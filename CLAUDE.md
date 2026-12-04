# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

Static HTML website for **Venuxsoft**, a T24/Temenos banking software consultancy. Built on the **Porto** HTML theme (Bootstrap 3). No build system, no package manager, no compilation step — files are served directly.

## Repository structure

The repo contains two diverged copies of the site:

- **Root level** (`index.html`, `home.html`, `contact-us.html`, `php/`, `css/`, `js/`, `vendor/`) — the active working copy
- **`roredegbe/`** — a separate copy (has `.ftpquota` / `.htaccess` suggesting prior FTP deployment); contains pages not present at root (`about-us.html`, `services.html`, `careers.html`) and also has its own `css/`, `js/`, `vendor/`, and `php/` subtrees

The two copies are **not mirrors** — each has pages the other lacks. When adding a new page, check both trees for the correct base template to use.

## Pages

| File | Purpose |
|------|---------|
| `index.html` / `home.html` | Homepage with revolution slider |
| `contact-us.html` | Contact form |
| `roredegbe/about-us.html` | About page |
| `roredegbe/services.html` | Services page |
| `roredegbe/careers.html` | Careers page |

## PHP backend

- `php/contact-form.php` — handles contact form submissions via PHPMailer, sends to `info@venuxsoft.com`
- `php/newsletter-subscribe.php` — newsletter subscription handler
- `php/twitter-feed.php` — Twitter/X feed via TwitterOAuth

PHPMailer lives in `php/php-mailer/`. The contact form reads from `$_POST` without sanitization — if modifying, add `htmlspecialchars()` or equivalent.

## Frontend stack

- **Bootstrap 3** (`css/bootstrap.css`, `vendor/bootstrap.js`)
- **jQuery** (vendor)
- **Revolution Slider** (`vendor/revolution-slider/`) — homepage hero
- **FlexSlider**, **FancyBox**, **Isotope** — various UI components
- **Custom JS**: `js/custom.js` (intentionally minimal), `js/theme.js`, `js/plugins.js`
- **View-specific JS**: `js/views/view.contact.js`, `js/views/view.home.js`

## Deployment

The site is deployed via FTP (evidenced by `.ftpquota` in `roredegbe/`). There is no CI/CD pipeline. To deploy, upload changed files from the root working copy to the server, mirroring the structure under `roredegbe/`.

## CSS customization

Theme CSS is in `css/theme.css` and `css/theme-elements.css`. Do not edit `css/bootstrap.css` directly. Page-specific overrides belong in `css/theme.css` or a new per-page stylesheet linked in that page's `<head>`.
