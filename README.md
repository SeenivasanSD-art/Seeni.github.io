# Seeni.github.io
# Seenivasan S. — Food Technology Portfolio

A responsive, single-page personal portfolio designed for GitHub Pages.

## 1. Personalise before publishing
Open `index.html` and replace:
- `YOUR_EMAIL@example.com` with your professional email address (both occurrences).
- `https://www.linkedin.com/` with your LinkedIn profile URL.
- The undergraduate education placeholder with your exact degree, college and year.
- Any experience or achievement wording that needs correction.

## 2. Add your photograph later
Add your preferred professional photograph to `assets/` (for example, `profile.jpg`).
In `index.html`, replace the `<div class="portrait"...>` block with:
```html
<div class="portrait reveal">
  <img src="assets/profile.jpg" alt="Seenivasan S"
       style="width:100%;height:100%;object-fit:cover;position:absolute;inset:0">
</div>
```
You can also remove the “Profile photograph coming soon” placeholder.

## 3. Add your CV
Place your PDF in `assets/` and name it exactly `Seenivasan_CV.pdf`.
The CV link in the navigation already points to this path.

## 4. Publish using GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `seenivasan-portfolio`.
2. Upload `index.html`, the `assets` folder and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site URL will usually be:
   `https://YOUR-GITHUB-USERNAME.github.io/seenivasan-portfolio/`

If you want the shorter URL `https://YOUR-GITHUB-USERNAME.github.io/`, name the repository exactly `YOUR-GITHUB-USERNAME.github.io`.

## Notes
- No build tools or paid hosting are required.
- The site is mobile responsive and uses standard HTML, CSS and JavaScript.
- Google Fonts are loaded from Google Fonts; system fonts will be used if unavailable.
- Check all placeholders and personal details before making the repository public.
