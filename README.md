# BNC-Prime Website (static)

This repository contains a simple static website for the BNC-Prime project.

## How to use

1. Replace `/images/hero.jpg` with your hero/banner image.
2. Optionally replace `/images/anime-header-1500x500.jpg` for social headers.
3. Edit `contract.json` when your token is deployed:
   - Set `deployed: true`
   - Fill `address` with your contract address (e.g. 0x1234...)
4. Push the repo to GitHub and connect to Vercel for automatic deploy.

## Files
- `index.html` — main site
- `contract.json` — deployment status used by site to show contract address
- `/images/` — images folder for hero and assets
