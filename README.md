# Pawtastic Pet Care UI

A React front-end prototype for a pet-care service, combining a promotional home page with a routed, multi-step onboarding experience for pet owners.

## Features
- Landing page describing care services, with reusable sections and visual assets.
- Six onboarding screens for service area, account details, contact information, pet category, pet profile and preferences.
- Back/next navigation and shared progress/sidebar components.

## Stack and structure
React 18, React Router 6, Material UI and CSS. `src/App.js` defines the routes, `src/component/Home_component/` contains marketing sections, `src/component/loginPart*.jsx` implements later onboarding screens, and `src/styles/` includes onboarding styling.

## Run locally
```bash
npm install
npm start
```
Open http://localhost:3000. `npm run build` creates a static build. This older dependency set may require a compatible Node.js version.

## Scope
This is a UI prototype, not a functioning pet-care booking platform. The steps are primarily visual forms; account creation, booking and persistence are not implemented. The historical project has not been rebuilt as part of this documentation update.
