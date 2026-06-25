# Mobile architecture

## Stack decision

The Chespanish mobile app will use:

- Expo
- React Native
- TypeScript
- Expo Router

## Role in the product

The mobile app is the main learning experience. It should focus on:

- onboarding
- authentication
- lessons
- progress
- missions/checkpoints
- audio and pronunciation experiences
- offline-friendly UX where useful

Backend product data should come from the Chespanish API, not from direct database writes.

## API relationship

The mobile app will call the API:

```text
mobile app -> Chespanish API -> Supabase Postgres
```

Expected local API variable:

```text
EXPO_PUBLIC_API_URL=http://localhost:8000
```

## Proposed project structure

```text
app/
  _layout.tsx
  index.tsx
  auth/
  lessons/
  progress/
src/
  api/
    client.ts
    health.ts
  components/
  features/
    auth/
    lessons/
    progress/
  theme/
  types/
assets/
```

## First milestone

The first mobile milestone is intentionally small:

- Expo app boots locally
- first screen renders a simple Chespanish shell
- app reads `EXPO_PUBLIC_API_URL`
- app calls `GET /health`
- loading, success, and error states are visible

After that, build the first auth/onboarding flow.
