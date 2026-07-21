# Measure B Funding

Measure B Funding is a web-based project transparency and reporting platform for the Transportation Authority. Built with Next.js and React, it enables the public to explore transportation projects funded through the countywide 2016 Measure B sales tax program. The platform provides searchable and filterable project listings, detailed project pages with funding allocations, contract awards, expenditures, maps, and supporting documents, as well as fiscal year expenditure reporting and interactive dashboards. Content is managed through Airtable, while Algolia powers fast full-text search and Mapbox delivers interactive mapping for project locations.

## Local development

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## Environment variables

The app requires the following environment variables to fetch Airtable data and publish Algolia search data:

- `NEXT_PUBLIC_ALGOLIA_APP_ID`
- `ALGOLIA_ADMIN_API_KEY`
- `AIRTABLE_BASE_ID`
- `AIRTABLE_API_KEY`

## Search publishing

Use the included task to publish the project index to Algolia:

```bash
npm run publish-search
```

This script reads Airtable `Projects` records and updates the Algolia index named `TAX_MEASURES_PROJECTS`.

## Notes

- `next.config.js` enables `images.unoptimized` and ignores TypeScript build errors.
- Metadata and branding in the app use `Measure B Funding - VTA` as the site title.
- The homepage aggregates totals for revenue collected, allocations, and expenditures.

## Useful files

- `app/layout.tsx` — site metadata and head setup
- `app/page.tsx` — home page entry point
- `lib/api.js` — Airtable data fetchers and cache wrapper
- `ui/` — user interface components
- `tasks/publish-search.js` — Algolia search indexing task
