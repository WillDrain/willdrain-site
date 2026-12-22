# Will Drain’s developer portfolio

[willdrain.dev](https://willdrain.dev) presents my client work, an independent reservation app and an ongoing experiment with AI answers grounded in customer reviews.

## Explore the work

- **[Tide & Table](https://github.com/WillDrain/restaurant-concept-demo)** — Follow a reservation from the guest form through server-side validation to PostgreSQL and the staff view.
- **[King Sauce](https://www.king-sauce.com)** — Explore a production store finder and ordering flow for Grand Royal Foods.
- **[Jones Pressure Washing](https://jonespressurewashnj.com)** — See the gallery, reviews and mobile contact flow for a South Jersey business.
- **ReViewline** — Open the write-up on the portfolio to see how I test whether answers cite the right reviews.

## How the portfolio works

The site uses Next.js 16, React 19, TypeScript and Tailwind CSS 4. [app/page.tsx](app/page.tsx) defines the project list and renders the landing page. Each project has a title, short description and technology list, with optional links to a live site, source code or write-up.

The hero uses a local poster and a remote video served through CloudFront. The linked applications run separately.

## Run locally

Use Node.js 22 and npm. From the repository root, run `npm install`, then `npm run dev`. Open [localhost:3000](http://localhost:3000).

Before submitting changes, run `npm run lint` and `npm run build`. Check the project links, keyboard navigation and mobile layout in the browser.
