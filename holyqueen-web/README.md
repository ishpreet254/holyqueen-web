# Holy Queen Credit Souhardha Co-operative Society — Website

Next.js (App Router) website for Holy Queen Credit Souhardha Co-operative
Society Ltd., Saraswathipuram, Mysuru.

## Getting started

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm start
```

## Project structure

```
src/
  app/            Routes (home, deposits, rates, calculators, leadership,
                  branch, contact, policies, ...), layout, sitemap, robots
  components/
    global/       Nav, footer, theme toggle, intro, motion and music
    sections/     Home page sections
    ui/           Shared building blocks (page hero, tables, accordion, ...)
  content/        All site content: rates, schemes, services, policies,
                  leadership, contact details (edit here, not in components)
  lib/            Calculator maths and PDF report
  styles/         Design tokens, light/dark themes, component styles
public/           Logo, fonts, leadership photos, ambient audio
```

## Updating content

- Contact details, address and hours: `src/content/site.js`
- Deposit rates (single source for menu, product pages and `/rates`):
  `src/content/rates.js`
- Leadership names, roles and photos: `src/content/leadership.js`
  (add a square photo to `public/leadership/` and set `photo:` on the entry)
- Production URL used for sitemap and metadata: `https://www.holyqueen.co.in`
