@AGENTS.md

# NDEFFO Mobile

Android and iOS app (Expo, React Native, TypeScript) for the NDEFFO multi-vendor
marketplace. It serves three kinds of user: buyers, sellers and service providers.

## The backend lives in a different repo

This app has no backend of its own. All data comes from the NDEFFO web platform,
a Nuxt 3 + Prisma app, by calling its HTTP API.

- Local path: `../ndeffo` (sibling folder, `Projects/NDEFFO/ndeffo`)
- GitHub: `Webdev-Pvt-Ltd-ZW/ndeffo`
- Local dev URL: `http://localhost:3000` (`npm run dev` in that folder)

Where to look in `../ndeffo` before building a screen:

- `server/api/` - every endpoint, laid out by feature (auth, products, cart,
  checkout, rfqs, quotations, seller, provider, conversations, notifications,
  payments, shipping, uploads and more). Read the handler to learn the exact
  request and response shape; do not guess.
- `server/utils/dto.ts` - how records are shaped before they are returned.
- `server/utils/session.ts` - sign-in, sessions, roles, two-factor.
- `shared/types/marketplace.ts`, `shared/enum-labels.ts`, `shared/listing.ts`,
  `shared/countries.ts`, `shared/languages.ts` - types, labels and rules shared
  by the web client. Mirror these here instead of inventing new ones.
- `prisma/schema.prisma` - the data model.
- `README.md` - seeded test accounts for each role.

## Rules for working across the two repos

- Mobile code is committed only here (`AshlyDhani/NDEFFO-Mobile-Apps`). Never
  put mobile code in `../ndeffo`.
- When the app needs something the API does not offer, the change belongs in
  `../ndeffo` and is committed there, separately. Say so before making it.
- Never read from or write to the database directly from this app.

## Known backend gaps for mobile (not yet done)

- Sessions are read only from the `nd_session` cookie. The app needs the same
  token accepted as an `Authorization: Bearer` header.
- The guest cart key is read only from the `nd_cart` cookie and needs a header
  equivalent too.
- There is no push notification endpoint or device token storage yet.
