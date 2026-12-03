# Events and APIs LLC — Hugo Static Site

Self-contained Hugo static site for **Events and APIs LLC**, parent company of **[Planned Wallet](https://www.plannedwallet.com)**, designed to run locally with `hugo serve` and deploy cleanly to static hosting (such as DigitalOcean App Platform or Nginx).

## Local Development

From inside the `enapillc` directory:

```bash
hugo serve
```

Then open `http://localhost:1313/`.

## Production Build

Clean any previous output and regenerate `public/`:

```bash
rm -rf public && hugo --minify
```

## Deploying to DigitalOcean

### Option 1: DigitalOcean App Platform (Static Site)
1. Deploy the `enapillc/` directory as a **Static Site** connected to your repository.
2. Configure:
   - **Source Directory**: `enapillc`
   - **Build Command**: `hugo --minify`
   - **Output Directory**: `public`

### Option 2: DigitalOcean Spaces / Droplet (Nginx)
Run `rm -rf public && hugo --minify` and upload the generated `public/` directory to your DigitalOcean Space or Nginx web root.
