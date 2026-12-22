# LaundryWide Project Guide

## What this project does

LaundryWide is a laundry-management platform with two connected applications:

1. A web point-of-sale (POS) and management dashboard for shop owners and staff.
2. A mobile marketplace app where customers can discover participating laundries and book pickups.

Both apps use Supabase for authentication and data. There is no separate application server in this repository: the web app queries Supabase directly, while selected mobile operations use PostgreSQL functions (RPCs).

## Repository map

| Path | Purpose |
| --- | --- |
| [`frontend/`](frontend/) | React web app for the public site and shop POS/dashboard |
| [`mobile/`](mobile/) | Expo / React Native customer app |
| [`supabase/`](supabase/) | Core database schema and web-app migrations |
| [`mobile/backend/`](mobile/backend/) | SQL that extends the POS database for the customer marketplace |
| [`marketing/`](marketing/) | Promotional video scripts, captures, and exports |
| [`memory/PRD.md`](memory/PRD.md) | Product requirements and product notes |

## Web app: shop management

The web app is built with React, React Router, and Tailwind CSS.

- [`frontend/src/index.js`](frontend/src/index.js) mounts the React application.
- [`frontend/src/App.js`](frontend/src/App.js) defines public routes and protected shop-management routes.
- [`frontend/src/context/AuthContext.jsx`](frontend/src/context/AuthContext.jsx) restores and tracks the Supabase sign-in session.
- [`frontend/src/components/ProtectedRoute.jsx`](frontend/src/components/ProtectedRoute.jsx) prevents signed-out users from opening protected pages.
- [`frontend/src/components/Layout.jsx`](frontend/src/components/Layout.jsx) provides navigation and the shared dashboard layout.

### Main web workflows

- **Dashboard:** [`frontend/src/pages/DashboardPage.jsx`](frontend/src/pages/DashboardPage.jsx) displays order and completed-revenue summaries, recent orders, and popular services.
- **New order:** [`frontend/src/pages/NewOrderPage.jsx`](frontend/src/pages/NewOrderPage.jsx) looks up a customer by phone, collects the service and weight, applies an optional offer, and submits an order.
- **Orders:** [`frontend/src/pages/OrdersListPage.jsx`](frontend/src/pages/OrdersListPage.jsx) searches and filters shop orders.
- **Online orders:** [`frontend/src/pages/OnlineOrdersPage.jsx`](frontend/src/pages/OnlineOrdersPage.jsx) lists mobile bookings and lets staff advance their status.
- **Services and offers:** [`frontend/src/pages/CatalogPage.jsx`](frontend/src/pages/CatalogPage.jsx) is shared by the service and offer management pages.
- **Settings:** [`frontend/src/pages/SettingsPage.jsx`](frontend/src/pages/SettingsPage.jsx) edits shop details, ready-time defaults, and online-order availability.
- **Public site and login:** [`frontend/src/pages/HomePage.jsx`](frontend/src/pages/HomePage.jsx) and [`frontend/src/pages/LoginPage.jsx`](frontend/src/pages/LoginPage.jsx).

The UI pages call [`frontend/src/lib/api.js`](frontend/src/lib/api.js), an API-shaped adapter. Calls such as `api.get("/orders")` do not go to a custom HTTP server. The adapter translates them into Supabase queries and writes, scopes records to the signed-in owner's shop, and shapes database rows for the UI.

The Supabase client is configured in [`frontend/src/lib/supabase.js`](frontend/src/lib/supabase.js). Reusable components live in [`frontend/src/components/`](frontend/src/components/), with shared UI primitives in [`frontend/src/components/ui/`](frontend/src/components/ui/).

## Mobile app: customer marketplace

The customer app is built with Expo, React Native, and TypeScript. [`mobile/App.tsx`](mobile/App.tsx) coordinates authentication, tab navigation, shop and order loading, location, and the booking flow.

The main mobile screens and components include:

- [`mobile/src/components/ExploreTab.tsx`](mobile/src/components/ExploreTab.tsx): shop browsing.
- [`mobile/src/components/OrderFlowModal.tsx`](mobile/src/components/OrderFlowModal.tsx): service, weight, pickup time, and address selection.
- [`mobile/src/components/OrdersTab.tsx`](mobile/src/components/OrdersTab.tsx): customer order history and status tracking.
- [`mobile/src/components/ProfileTab.tsx`](mobile/src/components/ProfileTab.tsx): customer profile and saved pickup addresses.
- [`mobile/src/auth.ts`](mobile/src/auth.ts): Google OAuth sign-in and callback handling.
- [`mobile/src/api.ts`](mobile/src/api.ts): Supabase client, RPC helper, local profile/address storage, and shared API utilities.
- [`mobile/src/types.ts`](mobile/src/types.ts): TypeScript data shapes used by the app.
- [`mobile/src/theme.ts`](mobile/src/theme.ts): shared colors, styles, and formatting helpers.

The normal booking flow is: choose a shop → choose a service and weight → select a pickup time and address → submit the order → track its status. A successful mobile booking is stored in the POS database, so shop staff can handle it from the web app.

Profile and saved-address information is stored locally with AsyncStorage. Real shop discovery, customer orders, and bookings require Supabase configuration. The optional demo preview uses local app state rather than the normal persisted booking flow.

## Database and data flow

[`supabase/schema.sql`](supabase/schema.sql) creates the core tables:

- `shops`: shop and owner information.
- `services`: a shop's services and prices.
- `offers`: percentage or flat discounts.
- `customers`: customer names and phone numbers, unique within a shop.
- `orders`: customer, service, weight, price, total, status, and timestamps.

The base schema enables Row Level Security (RLS). Policies associate rows with a shop and allow the authenticated owner of that shop to access them.

The mobile marketplace extends the POS schema. Apply [`mobile/backend/marketplace.sql`](mobile/backend/marketplace.sql) **after** the core schema. It adds partner-shop information and mobile-order ownership/pickup data, then defines database functions used by the app:

- `mobile_shops` and `mobile_services` expose participating shops and their active services.
- `mobile_place_order` validates and creates a customer booking.
- `mobile_my_orders` returns orders belonging to the signed-in customer.
- `mobile_toggle_online_orders` lets a shop owner enable or disable marketplace orders.

These functions give the mobile app controlled operations without granting it unrestricted access to POS tables. The order function validates requests, takes the service price from the database, associates the booking with the customer and shop, and uses a request ID to avoid duplicate orders when a submission is retried.

Other migrations add individual features:

- [`supabase/catalog_management_migration.sql`](supabase/catalog_management_migration.sql): owner access to manage services and offers.
- [`supabase/shop_settings_migration.sql`](supabase/shop_settings_migration.sql): shop settings and subscription metadata.
- [`supabase/demo_bookings_migration.sql`](supabase/demo_bookings_migration.sql): public demo-request submissions.
- [`supabase/production_rls_migration.sql`](supabase/production_rls_migration.sql): production access policies. Review this migration for your deployment before applying it, as it includes a shop/user-specific data update.

Apply migrations only when needed and in an order that follows their dependencies.

## Setup: web app

1. Create a Supabase project.
2. Run [`supabase/schema.sql`](supabase/schema.sql) in the Supabase SQL Editor.
3. Create the shop owner under **Authentication → Users**, then associate that user's ID with the correct row in `shops.user_id`.
4. Copy [`frontend/.env.example`](frontend/.env.example) to `frontend/.env` and set `REACT_APP_SUPABASE_URL` and `REACT_APP_SUPABASE_ANON_KEY`.
5. From the repository root, run:

   ```powershell
   Set-Location frontend
   npm install
   npm start
   ```

6. Open `http://localhost:3000`. Do not open `frontend/public/index.html` directly; it is a template used by the React build.

For service/offer editing, shop settings, public demo requests, or the mobile marketplace, apply the corresponding migrations described above.

## Setup: mobile app

1. Configure Supabase and apply the core schema plus [`mobile/backend/marketplace.sql`](mobile/backend/marketplace.sql).
2. Copy [`mobile/.env.example`](mobile/.env.example) to `mobile/.env` and set `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`.
3. From the repository root, run:

   ```powershell
   Set-Location mobile
   npm install
   npm start
   ```

4. Follow Expo's prompts to open the app in a simulator or development client.

Google sign-in also requires the provider and redirect URLs to be configured in Supabase and the OAuth provider. The app URL scheme and native platform settings are in [`mobile/app.json`](mobile/app.json).

`EXPO_PUBLIC_DEMO_OTP` is marked development-only in the mobile environment example. Do not enable a fixed demo code in a production build.

## Tests and useful commands

The mobile scripts are defined in [`mobile/package.json`](mobile/package.json):

```powershell
npm run typecheck
npm test
```

The marketplace test in [`mobile/tests/marketplace.mjs`](mobile/tests/marketplace.mjs) runs SQL against PGlite and checks migration repeatability, access boundaries, order validation, status synchronization, and retry handling.

The web scripts are defined in [`frontend/package.json`](frontend/package.json): `npm start`, `npm run build`, and `npm test`.

## Marketing assets

[`marketing/`](marketing/) contains promotional media and the source used to generate it. For example, [`marketing/promo-v3/render_promo.py`](marketing/promo-v3/render_promo.py) renders promotional videos from captured app screens. These files are not needed to run either application.

