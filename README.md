# Pritesh Pawar — Personal Portfolio

A clean, responsive, single-page portfolio for **Pritesh Pawar**, Software Engineer II at BlackRock. The site is built with semantic HTML, plain CSS and a small amount of vanilla JavaScript.

The project intentionally avoids a framework, package manager, build step, external fonts and third-party runtime dependencies. It is designed to be easy to maintain and deploy on GitHub Pages.

## Project details

- **Local project folder:** `pritesh-pawar-portfolio`
- **Recommended GitHub repository:** `power-pp.github.io`
- **GitHub Pages URL:** `https://power-pp.github.io/`
- **Stack:** HTML5, CSS3, vanilla JavaScript
- **Deployment:** GitHub Pages from the `main` branch and repository root

## Features

- Responsive layouts for mobile, tablet and desktop
- Compact hero message, balanced portrait placement and focused technology chips
- Two-column About layout with a contained, categorized Core Toolkit card; stacks cleanly on tablet and mobile
- Mobile navigation and a stacked hero layout below 700px
- Semantic page structure and keyboard-accessible navigation
- Mobile navigation menu with `aria-expanded` state and Escape-key support
- Reduced-motion preference support
- SEO metadata and Open Graph metadata
- Relative asset paths for GitHub Pages compatibility
- No build tools, framework dependencies or server-side code

## Project structure

```text
pritesh-pawar-portfolio/
├── index.html
├── README.md
├── .gitignore
├── .nojekyll
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── main.js
    └── images/
        ├── favicon.svg
        └── profile-placeholder.svg
```

## Requirements

For basic local preview, you only need a modern browser.

For the Git workflow, install:
- Git
- A GitHub account with access to `power-pp`

Visual Studio Code is optional but recommended.

## 1. Run locally

### Option A — open directly

Open `index.html` in your browser. This is enough for this static site.

### Option B — run a local HTTP server (recommended)

Open a terminal in the project root and run:

**macOS / Linux**
```bash
python3 -m http.server 8000
```

**Windows**
```powershell
py -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Stop the server with `Ctrl+C`.

Using a local server is closer to the way the site is served on GitHub Pages and avoids some browser restrictions that can affect local files.

## 2. Add your profile photo

Your original profile photograph is included at `assets/images/profile.webp` at its native **800 × 800** resolution. It has been converted to WebP for smaller file size and composited over white at the transparent edge pixels; the face, expression, lighting and background have not been regenerated or retouched. The hero photo frame uses a square aspect ratio to preserve the original composition.

To replace it later:

1. Save your chosen photo as `assets/images/profile.webp`.
2. Keep a square image where possible. The current CSS uses a square frame and `object-fit: cover`.
3. Keep the image alt text in `index.html` accurate.
4. Refresh the local page and check the photo on mobile, tablet and desktop.

Only publish a photo you are comfortable making publicly accessible.

## 3. Review before publishing

Before making the site public, verify:

- Your role titles and employment dates
- All impact metrics and achievement descriptions
- Your public GitHub project links
- Your LinkedIn profile URL and email address
- Your profile photo and its crop on mobile
- That no BlackRock confidential information, internal code, screenshots or system diagrams are included

The portfolio summarizes employer experience at a high level. Keep internal project names and non-public implementation details out of the public website.

## 4. Publish with GitHub Pages

For a personal GitHub Pages website, GitHub requires a user-site repository whose name matches the account username in this form:

`<username>.github.io`

For the GitHub account `power-pp`, create:

`power-pp.github.io`

### Step 4.1 — create the repository

1. Sign in to GitHub as `power-pp`.
2. Open [Create a new repository](https://github.com/new).
3. Set the repository name to **`power-pp.github.io`**.
4. Set visibility to **Public**.
5. Do not initialize it with a README, `.gitignore` or license because this project already contains those files.
6. Create the repository.

### Step 4.2 — initialize the local project

In your terminal, navigate to the project root (`pritesh-pawar-portfolio`) and run:

```bash
git init -b main
git add .
git commit -m "Initial personal portfolio"
```

If Git asks you to configure your identity, set the name and email you use for Git commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### Step 4.3 — connect and push to GitHub

Run:

```bash
git remote add origin https://github.com/power-pp/power-pp.github.io.git
git push -u origin main
```

Authenticate using GitHub's browser sign-in prompt or Git Credential Manager if prompted. Do not put a personal access token directly into the remote URL.

If you already have an `origin` remote, inspect it with `git remote -v` before adding or changing it.

### Step 4.4 — enable GitHub Pages

1. Open the `power-pp.github.io` repository on GitHub.
2. Select **Settings**.
3. Open **Pages** from the sidebar.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**.
6. Click **Save**.

GitHub Pages will publish the static site. The repository root contains `index.html`, which is the site's entry page.

### Step 4.5 — visit and share your website

Your public website URL will be:

**https://power-pp.github.io/**

Once it is live, you can:
- Add it to LinkedIn's **Contact info → Website**
- Add it to the LinkedIn **Featured** section
- Include it in your resume and job applications
- Share it directly with recruiters

The first deployment or a new update may take several minutes to become available. Check the **Actions** tab or **Settings → Pages** if the site does not appear.

## 5. Update the website later

After editing and testing locally, run:

```bash
git status
git add .
git commit -m "Update portfolio content"
git push
```

GitHub Pages will publish the latest commit from the configured branch.

## 6. Troubleshooting

### The site shows a 404

- Confirm that the repository is exactly `power-pp.github.io`.
- Confirm that `index.html` is in the repository root.
- Confirm that GitHub Pages is configured to publish `main` from `/ (root)`.
- Check the repository's **Actions** tab for deployment failures.

### CSS or images are missing

- Keep the relative paths exactly as shown in the project.
- Check filename capitalization. GitHub Pages hosting is case-sensitive.
- Make sure the `assets` directory was committed and pushed.

### My changes are not visible yet

- Confirm that the latest commit appears on GitHub.
- Check the deployment status under **Actions** or **Settings → Pages**.
- Refresh the browser without its cached copy (hard refresh).

### Git says `remote origin already exists`

Run:

```bash
git remote -v
```

If it points to the intended repository, keep it. Otherwise update it:

```bash
git remote set-url origin https://github.com/power-pp/power-pp.github.io.git
```

## Maintenance notes

- Keep the site content aligned with your current resume and LinkedIn profile.
- The core toolkit is displayed in a contained card with categories for languages, backend APIs, systems/performance, data/security and developer tools; retain only skills you can confidently discuss in an interview.
- Verify public achievement wording and rankings before publishing.
- Add new project cards only when the repository is public and ready for review.
- Compress large images before committing them.
- Never commit credentials, access tokens, private keys or employer-confidential material.
- This project does not collect visitor data or include analytics by default.

## Official GitHub documentation

- [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [Configuring a publishing source](https://docs.github.com/en/pages/configuring-a-publishing-source-for-your-github-pages-site)
