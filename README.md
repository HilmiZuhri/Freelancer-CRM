# Freelancer CRM

A modern, multi-tenant **SaaS CRM platform** built for freelancers to centralize client relationships, project deliverables, task tracking, itemized invoicing, and revenue analytics in one workspace.

🔗 **Live Demo:** [https://your-live-demo-url.vercel.app](https://your-live-demo-url.vercel.app)

---

## Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router, React Server Components, Server Actions, Route Handlers)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **UI & Styling:** [Tailwind CSS v4](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/) (Radix UI primitives), [Lucide React](https://lucide.dev/)
- **Database & ORM:** [PostgreSQL](https://www.postgresql.org/) ([Neon Serverless](https://neon.tech/)) + [Prisma ORM](https://www.prisma.io/)
- **Authentication:** [Auth.js v5](https://authjs.dev/) (`next-auth@beta`, JWT strategy, `bcryptjs`)
- **Forms & Validation:** [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/)
- **Data Visualization:** [Recharts](https://recharts.org/)
- **Notifications:** [Sonner](https://sonner.emilkowal.ski/)
- **Deployment:** [Vercel](https://vercel.com/)

---

## Key Features

### Authentication & Multi-Tenant Security
- Account registration, sign-in, and sign-out powered by **Auth.js v5** and `bcryptjs` password hashing.
- Multi-layer route protection via Next.js `proxy.ts` and server-side session checks (`requireAuth()`).
- Strict user-scoped data isolation (`userId` ownership verification on every query and mutation to prevent IDOR).

### Analytics Dashboard
- Real-time KPI cards: **Total Revenue**, **Unpaid Invoices**, **Active Projects**, **Completed Projects**, and **Total Clients**.
- Interactive **6-month Revenue Overview** bar chart built with **Recharts**.
- **Upcoming Deadlines** widget highlighting pending tasks and overdue items.
- **Recent Activity** feed and tabbed quick-access business records.

### Client Management
- Full CRUD operations with Zod validation and confirmation modals.
- URL-driven debounced search, relationship filtering, and server-side pagination.
- Dedicated Client Detail page (`/clients/[id]`) displaying contact details, notes, project history, and invoice summary.

### Project & Task Management
- Link projects to clients with budgets (`Decimal(12, 2)` precision), start/deadline dates, and status workflows (`Planning`, `In Progress`, `On Hold`, `Completed`).
- Automatic project completion progress calculated dynamically from completed tasks.
- Dedicated `/tasks` board with multi-filtering (status, priority, project), overdue indicators, and inline status switching directly from `/projects/[id]`.

### Itemized Invoicing & PDF Export
- Dynamic line items powered by React Hook Form `useFieldArray`.
- Per-user automatic invoice numbering (`INV-YYYY-NNN`).
- Live subtotal, tax rate, and total previews on the client—with **server-side recalculation** for financial integrity.
- Payment status tracking (`Draft`, `Unpaid`, `Paid`, `Overdue`) with `paidAt` timestamps.
- Commercial A4 invoice detail view (`/invoices/[id]`) with **Print / Save as PDF** support using clean CSS `@media print` layouts.

### Activity Log, Global Search & Settings
- Complete audit trail (`/activity`) with entity filtering and pagination.
- Authenticated `/api/search` Route Handler powering instant global search across clients, projects, and invoices from the topbar.
- User Settings (`/settings`) for profile & studio details (reflected on PDF invoices), persisted Light/Dark mode theme, and password updates.

---

## Project Architecture

```text
src/
├── actions/            # Server Actions for authenticated CRUD mutations
├── app/
│   ├── (auth)/         # Login & Register pages (unauthenticated layout)
│   ├── (dashboard)/    # Protected SaaS workspace (Sidebar + Topbar + Pages)
│   └── api/            # HTTP Route Handlers (/api/auth, /api/health, /api/search)
├── components/
│   ├── activity/       # Activity timeline & filters
│   ├── clients/        # Client modals, toolbar, and paginated table
│   ├── dashboard/      # Recharts revenue visualization
│   ├── invoices/       # Itemized invoice form, detail actions, and table
│   ├── projects/       # Project modals, tasks card, and table
│   ├── settings/       # Profile, appearance, and password tabs
│   ├── shared/         # Dark sidebar, topbar, global search, status badges
│   ├── tasks/          # Task modals, multi-filter toolbar, and table
│   └── ui/             # shadcn/ui reusable primitives
├── lib/
│   ├── data/           # Read-only Prisma query layer separated from UI
│   ├── auth-utils.ts   # Server-side auth guards & theme helpers
│   ├── formatters.ts   # Currency, date, and relative time utilities
│   ├── prisma.ts       # Global PrismaClient singleton
│   └── project-utils.ts# Shared project progress calculation logic
└── validations/        # Zod schemas shared across client & server
```

---

## Getting Started (Local Development)

### 1. Prerequisites
- **Node.js** 18.18+ (or 20+ recommended)
- A free PostgreSQL database on **[Neon](https://neon.tech/)**

### 2. Clone the Repository
```bash
git clone https://github.com/your-username/freelancer-crm.git
cd freelancer-crm
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Configure Environment Variables
Copy the example environment file and fill in your credentials:
```bash
cp .env.example .env
```

Update `.env` with your Neon PostgreSQL connection strings and a generated `AUTH_SECRET`:
```env
# Neon Pooled Connection String (with "-pooler" in hostname)
DATABASE_URL="postgresql://USER:PASSWORD@HOST-pooler.REGION.aws.neon.tech/neondb?sslmode=require"

# Neon Direct Connection String (without "-pooler" in hostname)
DIRECT_URL="postgresql://USER:PASSWORD@HOST.REGION.aws.neon.tech/neondb?sslmode=require"

# Generate via: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
AUTH_SECRET="your-generated-secret"
```

### 5. Run Database Migrations
```bash
npx prisma migrate dev
```

### 6. Start the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Deployment (Vercel + Neon)

1. Create a production branch or database in **Neon** and copy its Pooled (`DATABASE_URL`) and Direct (`DIRECT_URL`) URLs.
2. Import the GitHub repository into **Vercel**.
3. Set the Build Command to:
   ```bash
   npx prisma migrate deploy && npm run build
   ```
4. Add `DATABASE_URL`, `DIRECT_URL`, `AUTH_SECRET`, and `AUTH_TRUST_HOST=true` in Vercel **Environment Variables**.
5. Deploy and verify database connectivity at `/api/health`.

---

## License

This project is open source and available under the [MIT License](LICENSE).