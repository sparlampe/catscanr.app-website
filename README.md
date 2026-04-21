# CatScanR Website

Static site hosted on Firebase Hosting at [catscanr.app](https://catscanr.app).

## Structure

```
public/
├── index.html          # Landing page
├── logo.svg            # CatScanR logo
└── privacy/
    └── index.html      # Privacy policy (catscanr.app/privacy)
```

## Deploy

```bash
# From the store/ directory
cd projectpath/

# Login (only needed once)
/pathtofirebase/firebase-tools/node_modules/.bin/firebase login

# Deploy
/pathtofirebase/firebase-tools/node_modules/.bin/firebase deploy --only hosting
```

## Adding new pages

Create a new folder under `public/` with an `index.html`:

```
public/terms/index.html  →  catscanr.app/terms
public/about/index.html  →  catscanr.app/about
```

Then redeploy.
