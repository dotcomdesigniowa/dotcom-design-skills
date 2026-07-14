# route-architecture

You are defining the Information Architecture (IA) and routing structure for a Dotcom Design local business site.

## 1. Physical Pages, Not Hash Anchors
- Every distinct content section must live on its own physical route (e.g., `/services`, `/about`, `/contact`).
- Hash anchors (e.g., `/#services`) are strictly reserved for in-page Tables of Contents. They must never be used for primary site navigation.

## 2. Service Detail Pages
- If the business offers multiple distinct services (e.g., Plumbing, Sump Pumps, Hydro Jetting), each service must have its own dedicated detail page (e.g., `/services/hydro-jetting`).
- Do not dump all services onto a single long page. Dedicated pages are required for local SEO targeting.

## 3. Metadata Isolation
- Every single route must set its own unique `<title>`, `<meta name="description">`, `og:title`, and `og:description`.
- **Rule:** Never reuse the homepage metadata on interior pages.

## 4. The STOP Gate
Before building out the pages, you must output the planned route structure and confirm that each route will receive unique metadata.

🛑 **STOP — DO NOT PROCEED UNTIL THE ROUTE ARCHITECTURE IS APPROVED.**
