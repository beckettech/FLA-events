# FLA Events

<p align="center">
  <img src="public/logo-sm.png" alt="FLA Events" width="80" height="80" />
</p>

A site for finding concerts, festivals, sports, arts, food, and nightlife across Florida.

Live at [flaevents.com](https://www.flaevents.com).

## Features

### Event discovery

Browse events across Florida. Filter by category, region, date, and price.

<img src="screenshots/home.png" width="250" />

### Interactive map

Explore events on a map. Tap a marker for details, or filter by region.

<img src="screenshots/map.png" width="250" />

### Event details

Every event includes venue info, pricing, directions, share and save, and ticket links.

<img src="screenshots/event-detail.png" width="250" />

### Category filtering

One-tap filters for Music, Sports, Arts, Food, Nightlife, Festivals, Film, Family, and Car Shows.

<img src="screenshots/music-filter.png" width="250" />

### Mobile layout and themes

Built for phones first, with dark and light themes, scrolling, and swipe gestures.

### Automated event updates

Events are scraped and updated daily via Vercel Cron Jobs.

### Sponsorship

A built-in sponsorship path for event organizers who want to promote an event.

### Authentication

NextAuth.js with Google OAuth, magic links, and profile management.

## Getting started

Copy `.env.example` to a local env file and fill in the values it lists, including `GOOGLE_API_KEY`, `GOOGLE_CSE_ID`, and `DATABASE_URL`. Do not commit that file.

```
npm install
npx prisma generate
npm run dev
```

The app runs on port 3000.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4 + shadcn/ui |
| Database | PostgreSQL via Prisma ORM |
| Auth | NextAuth.js |
| Maps | Leaflet |
| Animations | Framer Motion |
| State | Zustand + TanStack Query |
| Hosting | Vercel |

## Regions

| Region | Coverage |
|--------|----------|
| SoFlo | Miami, Fort Lauderdale, West Palm Beach |
| Central Florida | Orlando, Daytona Beach, Space Coast |
| Tampa Bay | Tampa, St. Petersburg, Clearwater, Sarasota |
| SWFL | Naples, Fort Myers, Cape Coral |
| North Florida | Jacksonville, Gainesville, St. Augustine |
| Panhandle | Pensacola, Tallahassee, Panama City |

Events are listed across these six regions and eight categories, and are scraped and cleaned up daily.

## License

MIT License. See [LICENSE](LICENSE) for details.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Author

[BEK Tech](https://github.com/beckettech) · [bek-tech.com](https://www.bek-tech.com)
