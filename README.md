# Garbage Collection Management System

A static, browser-only collection scheduling and monitoring application. It runs from `index.html` and can be published with GitHub Pages; it does not require PHP, MySQL, a backend server, or third-party JavaScript packages.

## Features

- Public landing page, dashboard, schedules, collection history, announcements, and reports.
- Separate local administrator and garbage-collector interfaces.
- Schedule creation, custom campus areas, built-in waste classifications, and administrator-managed custom garbage types.
- Collector route assignment and status updates: Pending, In Progress, Collected, and Not Collected. A reason is required for unsuccessful collection.
- Admin tools for collection records, accounts, areas, announcements, complaints, activity history, filters, and CSV reports.
- Responsive layouts for phones, tablets, and desktop browsers.
- Local persistence in browser `localStorage`; no server or build step.

## Important static-site limitations

This application stores its data in the browser that is using it. Each browser/device has a separate data store. An administrator's changes do **not** synchronize to collectors or other viewers on their devices. Clearing the browser's site data can permanently remove that browser's records.

The login and role checks are a convenience for organizing the interface, **not secure access control**. Users can inspect or alter a static site's JavaScript and browser storage. Passwords are processed into salted PBKDF2 hashes rather than stored as plain text, but those local hashes are not equivalent to server-side authentication. Do not use real or reused passwords, and do not enter sensitive, personal, or confidential information. Complaint details and operational records are stored as readable browser data.

GitHub Pages publishes the same static files to everyone. It does not host PHP, run a database, or provide shared accounts and data. This version intentionally has no backend.

Existing records from the former MySQL application are not automatically copied into browser storage. Keep a private backup of the old database before retiring it; never publish its SQL export in a public repository.

## Run locally

Open `index.html` in a recent browser. JavaScript and browser storage must be enabled. For password hashing, use a browser that supports the Web Crypto API; GitHub Pages is served over HTTPS and supports it.

On first use in a browser, choose **Administrator login** and create a local administrator account. Use **User accounts** to create collector accounts, then add areas and schedules and assign collectors. Those accounts and records exist only in that browser.

## Publish with GitHub Pages

1. Create a GitHub repository and add the project files. Do not commit browser data exports, credentials, or personal records.
2. Push the files to the repository's `main` branch. The workflow at `.github/workflows/pages.yml` publishes the repository when changes are pushed.
3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Open the **Actions** tab and wait for **Publish static site to GitHub Pages** to complete.
5. Visit the Pages URL shown in the workflow or Pages settings. Project sites normally use `https://OWNER.github.io/REPOSITORY/`.

If the repository's default branch is not `main`, update the branch in `.github/workflows/pages.yml` to match. No build command, package installation, database configuration, or environment secrets are required.

## Data handling

- The application creates its local data store on first change using the `gcms-static-data-v1` key in browser `localStorage`.
- The signed-in role is kept in `sessionStorage` for the current browser tab session.
- A separate device or browser starts with its own empty data and local accounts.
- Browser storage is not encrypted. Do not treat it as a secure record system or use it for sensitive information.
- No remote analytics, APIs, external fonts, or third-party runtime libraries are used.

## Project structure

```text
index.html
assets/
  css/app.css
  js/app.js
.github/
  workflows/pages.yml
README.md
.gitignore
```

## Browser support and verification

Use a current version of Chrome, Edge, Firefox, or Safari with JavaScript and `localStorage` enabled. Test account setup and sign-in, schedule assignment and progress updates, filtering, reports, and persistence in the browser that will hold the data. A successful Pages deployment verifies that the static site is published; it does not make browser data shared across users.
