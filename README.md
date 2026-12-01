# Foundwell — Business Structure Landing Page

A single-page, mobile-responsive site that helps entrepreneurs choose between a Sole Proprietorship, LLC, S-Corp and C-Corp.

Built with plain HTML, Tailwind CSS (CDN) and vanilla JavaScript. There is no build step: open `index.html` in a browser or deploy the folder to any static host (GitHub Pages, Vercel, Netlify, Render).

## Sections

1. **Hero:** headline, subheadline and the "Find Your Best Business Structure" CTA.
2. **Interactive entity quiz:** three questions (net profit, liability risk, outside investors) that recommend a Sole Prop, LLC, S-Corp or C-Corp, with "why it fits" and "watch out for" notes. The result is highlighted in the comparison table.
3. **Comparison table:** liability protection, tax treatment, self-employment tax, paperwork and best-fit use. On phones it becomes stacked cards.
4. **Pricing:** Free Checklist, $49 Launch Kit, $299 1-on-1 Strategy & Setup.
5. **Lead capture footer:** email signup for the free Tax-Saving Launch Checklist.

## Connect payments and email

At the top of the script in `index.html`, fill in `CONFIG`:

```js
const CONFIG = {
  checkout: { kit: 'https://buy.stripe.com/...', pro: 'https://buy.stripe.com/...' },
  leadEndpoint: 'https://formspree.io/f/xxxxxxx' // any endpoint that accepts a JSON POST
};
```

- When a checkout link is empty, the paid buttons open an email-capture dialog instead.
- When `leadEndpoint` is empty, the forms show their success state but send nothing.

## Deploy with GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)`.

## Disclaimer

The page content is general education, not legal or tax advice.
