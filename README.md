# Google Play Privacy Policies & Terms Hub

This repository hosts the public **Privacy Policies** and **Terms & Conditions** for Google Play applications published by **Jaanvin Shaji (KURN Sanctuary Initiative)**.

## Structure

- `index.html` — Main hub page listing all applications 1 by 1.
- `mindful-space.html` — Complete Privacy Policy, Android Device Permissions, Terms of Condition, Clinical Disclaimer, and Grievance Contact for **Mindful Space**.

## Publishing on GitHub Pages

1. Create a new **public** GitHub repository (for example, `kurn-legal-policies`).
2. Upload or push the files in this folder (`index.html`, `mindful-space.html`, `README.md`) to the `main` branch.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Click **Save**.
5. After 1–2 minutes, your site will be live at:
   - Hub page: `https://uiiuopy.github.io/privacy-policy-and-terms-and-condition-kurn-/`
   - **Mindful Space (paste this into Google Play Console):**
     `https://uiiuopy.github.io/privacy-policy-and-terms-and-condition-kurn-/mindful-space.html`

## Adding Future Apps (App #2, #3, …)

1. Create a new HTML file in this folder (e.g., `app-name.html`). You can copy `mindful-space.html` as a starting template so the styling, dark mode, and back link match.
2. Open `index.html`, duplicate the `<article class="app-card">` block for App #1, and update the app number, title, description, last updated date, and `href` links.
3. Commit and push to `main` — GitHub Pages updates automatically.
