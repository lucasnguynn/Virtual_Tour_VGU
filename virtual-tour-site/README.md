# Virtual Tour Landing Page

This repository hosts a landing page for an Unreal Engine virtual tour experience.

## About

This is a static website that serves as a download portal for a virtual tour application built with Unreal Engine. The tour is distributed as a downloadable Windows executable — it does **not** run in the browser.

## Distribution

The virtual tour is distributed via **GitHub Releases**. Users can download the latest Windows executable directly from the Releases section of this repository.

## Files

- `index.html` — The main landing page with title, description, and download button
- `style.css` — Modern, responsive styling for the landing page

## Usage

1. Clone or download this repository
2. Update the download button's `href` attribute in `index.html` to point to your GitHub Release asset URL
3. Deploy to your preferred static hosting service (GitHub Pages, Netlify, Vercel, etc.)

## Customization

To update the download link, edit `index.html` and replace the `#` in the button's `href` attribute with your actual release URL:

```html
<a href="https://github.com/yourusername/yourrepo/releases/download/v1.0/VirtualTour.exe" class="download-button">
    Download Virtual Tour (Windows)
</a>
```
