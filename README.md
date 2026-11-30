# rosanorthstar.com

Single-page portfolio for Rosa Northstar. Plain static HTML and CSS, no build step, so every word is in the HTML that crawlers and AI agents read.

- `index.html`: the page. Colors follow the visitor's system setting: blush and raspberry by default (light), charcoal and dusty pink in dark mode.
- `favicon.svg`: rose mark that switches color with the browser theme.
- `fonts/`: self-hosted Josefin Sans (300, 400) and Montserrat (400, 500), both under the SIL Open Font License.
- `robots.txt`, `sitemap.xml`: crawler basics.

## Deploy

Import the repo in Vercel (Framework preset: Other, no build command, output directory: root), then add `rosanorthstar.com` under Project Settings → Domains.

## Local preview

```
npx serve .
```
