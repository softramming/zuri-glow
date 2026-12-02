# Zuri Glow — Portfolio Demo Website

A four-page, responsive, custom-coded static website concept for a fictional botanical skincare and facial studio. Built with HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — Home
- `services.html` — Services
- `about.html` — Our story
- `contact.html` — Contact form
- `success.html` — Form confirmation
- `404.html` — Not-found page

## Run locally
Open `index.html` in a browser, or run a local static server from this folder:

```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Deploy to Netlify
1. Create a new GitHub repository and upload the contents of this folder.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Connect the GitHub repository.
4. Set the publish directory to `.` (no build command is needed).
5. Deploy the site.
6. After the first deployment, Netlify detects the HTML form named `zuri-glow-enquiry`. Submit a test enquiry.
7. In Netlify, open **Forms** and confirm submissions are being captured. Configure email notifications under the form's notification settings to forward submissions to the studio's email address.

The form uses Netlify Forms (`data-netlify="true"`). It will not process submissions when opened directly from a local file or hosted on GitHub Pages. Use Netlify for the working form unless you configure a separate form provider.

## Before presenting as a real client website
Zuri Glow is a fictional portfolio brand. Replace the demo email, studio location, imagery, and any sample brand details with the real client's approved content before commercial use. The image assets currently load from Unsplash URLs and therefore require an internet connection.

## Customization
- Colors are CSS variables at the top of `assets/style.css`.
- Navigation and content are in each HTML file.
- Mobile menu, year display and reveal animations are in `assets/script.js`.
