# app-meta

This repository hosts **legal pages** (privacy policies and terms of service) for my mobile and desktop apps. The site is published via [GitHub Pages](https://pages.github.com/) and is available at:

**https://rinku-k.github.io/app-meta/**

---

## Adding a new app

To add legal pages for another app:

1. **Create a folder** named after your app (e.g. `mynewapp/`).

2. **Add the legal pages** inside that folder:
   - `mynewapp/privacy.html` – Privacy Policy
   - `mynewapp/terms.html` – Terms & Conditions  
   You can copy `motiv/privacy.html` and `motiv/terms.html` as starting templates, then replace the content.

3. **Update the landing page** (`index.html` in the repo root): add a new list item with your app name and links to `appname/privacy.html` and `appname/terms.html`.

   Example:
   ```html
   <li>
     <span class="app-title">My New App</span>
     <div class="links">
       <a href="mynewapp/privacy.html">Privacy Policy</a>
       <a href="mynewapp/terms.html">Terms &amp; Conditions</a>
     </div>
   </li>
   ```

4. Commit and push. GitHub Pages will serve the new pages at:
   - `https://rinku-k.github.io/app-meta/mynewapp/privacy.html`
   - `https://rinku-k.github.io/app-meta/mynewapp/terms.html`

---

## GitHub Pages setup

- **Source:** Deploy from the `main` branch, root folder (`/`).
- **URLs:** All pages are served under `https://rinku-k.github.io/app-meta/`.
- A `.nojekyll` file in the repo root ensures static HTML is served without Jekyll processing.
