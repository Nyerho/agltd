# Deploying to Cloudflare Pages

This repository is a static multi-page HTML site. The Cloudflare build stages only the pages and browser assets into `dist/`; Firebase configuration, rules, local helper scripts, and Git metadata are not part of the deployed website.

## Connect the repository to Cloudflare Pages

1. In the Cloudflare dashboard, create a **Pages** project and connect `Nyerho/agltd`.
2. Use the repository root as the root directory.
3. Set the build command to `npm run build` and the build output directory to `dist`.
4. Deploy. The build has no third-party npm dependencies and requires Node.js.

For a local build, run `npm run build` and serve the resulting `dist/` directory with any static file server. The generated `dist/` directory is intentionally not committed.

## Routing and headers

The site serves its existing `.html` pages as-is; it does not use a single-page-app fallback. `/` serves `index.html` automatically. `/admin` redirects to `/admin.html`. Cloudflare Pages applies the response headers in `dist/_headers`, including conservative HTML caching and longer static asset caching.

## Firebase services remain separate

The website's browser code initializes the existing Firebase project. Moving static hosting to Cloudflare does **not** migrate Firestore, Firebase Storage, Analytics, authentication, rules, or indexes. Review and deploy Firebase rules separately with the Firebase CLI if required. Restrict the Firebase project's authorized domains to the Cloudflare Pages hostname and any custom domains in Firebase Authentication / App Check as applicable. Firebase web configuration values are client-side identifiers; access control must be enforced with Firebase security rules, never by hiding the web config.

The existing `firebase.json` still contains Firebase-specific configuration and currently references a hosting directory that is not present in this repository. It is not used by the Cloudflare build; keep it only if Firebase tooling is still needed for backend rule deployment.
