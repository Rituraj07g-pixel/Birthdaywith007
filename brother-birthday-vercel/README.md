# Elder Brother's Birthday Website (G.O.A.T. Edition)

Ready-to-deploy static website package for **Vercel**.

## Files Included
- `index.html` — Complete birthday website (includes your latest edits and embedded banner image)
- `vercel.json` — Vercel routing & clean URL configuration
- `package.json` — Helper scripts for local preview and Vercel CLI deploy
- `.gitignore` — Standard ignores for Git & `.vercel` metadata

## Option 1: Deploy via Vercel CLI (Fastest)
1. Unzip this folder and open a terminal inside `brother-birthday-vercel/`.
2. Run:
   ```bash
   npx vercel --prod
   ```
3. Follow the prompts to log in and confirm the project — Vercel will output your live URL immediately.

## Option 2: Deploy via GitHub + Vercel Dashboard
1. Push the contents of `brother-birthday-vercel/` to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new), import the repository, keep **Framework Preset** as `Other`, and click **Deploy**.
