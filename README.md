# JetWash (Pvt) Ltd website

The public website of JetWash (Pvt) Ltd, an industrial cleaning and maintenance company founded in 1998. Built and
maintained by Julius (keoramets).

It's **frontend only**: Next.js builds every page as a static file (`output: 'export'` in `next.config.mjs`), and
Netlify serves them. There's no server, database, sign-in or client portal. The contact and quote request forms go
to **Netlify Forms**, which stores each submission and emails it to JetWash.

The earlier full-stack version (client and admin portals, PostgreSQL, Railway) is kept on the branch
`archive/fullstack-portal`.

## Pages

Home, About, Services (one page per service), Projects, Who we work with, Contact (with a Google map), Request a
Quote, Privacy and Terms. Plus `sitemap.xml`, `robots.txt` and the web manifest, all written at build time.


## Photography

The photos in `public/images/photos/` are free stock photos from Unsplash (listed in `lib/photos.js`). They show the
kind of work JetWash does, not JetWash's own jobs, staff or equipment: never caption them as JetWash work and never
use them for projects. To use JetWash's own photos, replace a file with one of the same name (landscape, about 1600
pixels wide, JPG) and update its `alt`, `by` and `source` in `lib/photos.js`.
