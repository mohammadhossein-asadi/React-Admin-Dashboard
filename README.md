# React Admin Dashboard

<div align="center">

![React Admin Dashboard Logo](public/logo.png)

**Production-Ready Admin Panel with React, TypeScript, TanStack & shadcn/ui**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154?logo=reactquery&logoColor=white)](https://tanstack.com/query)
[![TanStack Table](https://img.shields.io/badge/TanStack_Table-8-000000?logo=react&logoColor=white)](https://tanstack.com/table)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Latest-000000?logo=shadcnui&logoColor=white)](https://ui.shadcn.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[🇬🇧 English](#-react-admin-dashboard) • [🇮🇷 فارسی](README.fa.md) • [📖 Documentation](#-documentation) • [🚀 Quick Start](#-quick-start) • [🤝 Contributing](#-contributing)

</div>

---

## 🌟 Overview

**React Admin Dashboard** is a comprehensive, production-ready **admin panel starter** built with **Next.js 15**, **React 19**, **TypeScript**, **TanStack Query v5**, **TanStack Table v8**, and **shadcn/ui**. Includes **authentication**, **RBAC**, **data tables**, **forms**, **charts**, **dark mode**, and **Persian RTL support** out of the box.

### 🎯 Why This Dashboard?

| Problem                          | Solution                                                               |
| -------------------------------- | ---------------------------------------------------------------------- |
| Admin panels take weeks to build | **Ready in minutes** — CRUD, auth, tables, forms included              |
| Inconsistent data fetching       | **TanStack Query** — caching, deduping, optimistic updates             |
| Complex tables are hard          | **TanStack Table v8** — sorting, filtering, pagination, virtualization |
| Design system fragmentation      | **shadcn/ui** — 40+ accessible, customizable components                |
| No Persian support               | **Full RTL** — Vazirmatn, Jalali, Persian numbers                      |

---

## ✨ Features

### 🔐 **Authentication & Authorization**

- **NextAuth.js** — Credentials, OAuth (GitHub, Google, GitLab)
- **JWT sessions** — HttpOnly cookies, refresh rotation
- **RBAC** — Roles (Super Admin, Admin, Manager, Editor, Viewer)
- **Permissions** — Resource-action matrix (users:read, posts:write, etc.)
- **Route protection** — Middleware + server-side checks
- **Session management** — Active sessions, revoke, device tracking

### 📊 **Data Tables (TanStack Table v8)**

| Feature               | Included                                  |
| --------------------- | ----------------------------------------- |
| **Sorting**           | Multi-column, custom sort fns             |
| **Filtering**         | Global, column, fuzzy, date range, select |
| **Pagination**        | Client/server, page size selector         |
| **Selection**         | Row, checkbox, range, shift-click         |
| **Expansion**         | Detail rows, nested tables                |
| **Editing**           | Inline, modal, bulk edit                  |
| **Virtualization**    | @tanstack/react-virtual for 10k+ rows     |
| **Export**            | CSV, Excel, PDF, clipboard                |
| **Column visibility** | Show/hide, pin, resize, reorder           |
| **Grouping**          | Aggregations, summaries                   |

### 📝 **Forms (React Hook Form + Zod)**

- **Schema-first** — Zod validation, inferred types
- **Field types** — Text, select, multi-select, date, datetime, file, rich text
- **Arrays** — Dynamic fields, min/max, reorder
- **Wizards** — Multi-step with validation per step
- **Async validation** — Unique checks, API lookups
- **Persian dates** — Jalali picker with Gregorian storage

### 📈 **Charts & Analytics (Recharts)**

- **Line, Bar, Area, Pie, Radar, Scatter, Composed**
- **Responsive** — Container queries, resize observer
- **Dark mode** — Automatic theme sync
- **Tooltips** — Custom, formatted, animated
- **Legends** — Interactive, paginated
- **Real-time** — WebSocket/SSE updates (TanStack Query)

### 🎨 **UI Components (shadcn/ui)**

- **40+ components** — Button, Input, Select, Dialog, Table, Tabs, Toast, etc.
- **Radix UI primitives** — Accessible, unstyled, composable
- **Tailwind CSS v4** — CSS variables, dark mode, container queries
- **Theming** — CSS variables, multiple color schemes
- **Animations** — Framer Motion / Motion integration

### 🌍 **Persian-First Experience**

| Feature          | Implementation                                  |
| ---------------- | ----------------------------------------------- |
| **RTL Layouts**  | Tailwind RTL + CSS logical properties           |
| **Typography**   | Vazirmatn for Persian, Inter for Latin          |
| **Calendar**     | Jalali (date-fns-jalali) with Gregorian storage |
| **Numerals**     | Persian digits (۱۲۳) in tables, charts, inputs  |
| **Date Picker**  | Jalali calendar component                       |
| **Number Input** | Persian digits with auto-conversion             |

---

## 🏗️ Architecture

### Tech Stack

| Layer             | Technology               |
| ----------------- | ------------------------ |
| **Framework**     | Next.js (App Router)     |
| **Runtime**       | React 19                 |
| **Language**      | TypeScript 5 (Strict)    |
| **Styling**       | Tailwind CSS v4          |
| **Data Fetching** | TanStack Query v5        |
| **Tables**        | TanStack Table v8        |
| **Forms**         | React Hook Form v7 + Zod |
| **Charts**        | Recharts                 |
| **UI**            | shadcn/ui + Radix UI     |
| **Auth**          | NextAuth.js              |
| **State**         | Zustand                  |
| **Deployment**    | Vercel                   |

### Project Structure

```
React-Admin-Dashboard/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (dashboard)/
│   │   │   ├── dashboard/        # Overview with charts
│   │   │   ├── users/            # User management
│   │   │   ├── roles/            # RBAC management
│   │   │   ├── settings/         # App settings
│   │   │   └── audit-logs/       # Activity logs
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   ├── roles/
│   │   │   └── audit/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── middleware.ts
│   │   └── providers.tsx
│   ├── components/
│   │   ├── ui/                   # shadcn/ui (40+)
│   │   ├── tables/               # DataTable, ColumnDefs
│   │   ├── forms/                # FormField, FormArray
│   │   ├── charts/               # Chart wrappers
│   │   └── layout/               # Sidebar, Header, Breadcrumbs
│   ├── hooks/
│   │   ├── useUsers.ts
│   │   ├── useRoles.ts
│   │   └── usePermissions.ts
│   ├── lib/
│   │   ├── auth.ts
│   │   ├── prisma.ts
│   │   ├── utils.ts              # cn(), formatters, persian
│   │   ├── validations/          # Zod schemas
│   │   └── permissions.ts        # RBAC helpers
│   ├── store/
│   └── types/
├── .env.example
├── package.json
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 20+
- **PostgreSQL** 15+

### Installation

```bash
git clone https://github.com/mohammadhossein-asadi/React-Admin-Dashboard.git
cd React-Admin-Dashboard
npm install
cp .env.example .env.local
# Edit .env.local
npm run db:generate
npm run db:push
npm run db:seed
npm run dev
```

### Environment Variables

```env
DATABASE_URL=postgresql://...
NEXTAUTH_SECRET=...
NEXTAUTH_URL=http://localhost:3000

# OAuth
GITHUB_CLIENT_ID=...
GOOGLE_CLIENT_ID=...

# Optional
RESEND_API_KEY=...
EMAIL_FROM="Admin <noreply@admin.app>"
```

---

## 🛠️ Development

```bash
npm run dev          # Dev server
npm run build        # Production build
npm run start        # Production server
npm run db:studio    # Prisma Studio
npm run lint         # ESLint
npm run typecheck    # tsc --noEmit
npm test             # Vitest
```

---

## 📚 Documentation

| Document                             | Description             |
| ------------------------------------ | ----------------------- |
| [Architecture](docs/ARCHITECTURE.md) | System design           |
| [Table Guide](docs/TABLES.md)        | TanStack Table patterns |
| [Form Guide](docs/FORMS.md)          | React Hook Form + Zod   |
| [RBAC](docs/RBAC.md)                 | Permission system       |
| [Deployment](docs/DEPLOYMENT.md)     | Vercel guide            |

---

## 🚀 Deployment

### Vercel + Neon

```bash
vercel --prod
# Add env vars
# Connect Neon PostgreSQL
```

---

## 🔒 Security

- **NextAuth.js** — Secure sessions, JWT rotation
- **RBAC** — Server-side permission checks
- **Prisma** — SQL injection prevention
- **Zod** — Input validation on all mutations
- **Rate limiting** — On auth, API endpoints
- **CSP** — Headers via middleware
- **Audit logging** — All mutations tracked

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📋 Roadmap

- [x] Auth + RBAC
- [x] Data tables (full feature set)
- [x] Forms + validation
- [x] Charts + dark mode
- [x] Persian RTL
- [ ] Audit log UI
- [ ] Bulk actions (import/export)
- [ ] Advanced filters (saved views)
- [ ] Real-time updates (SSE)
- [ ] Mobile responsive tables
- [ ] Command palette (⌘K)

---

## 📄 License

**MIT License** — See [LICENSE](LICENSE)

---

## 🙏 Acknowledgments

- **Next.js**, **TanStack Query**, **TanStack Table**, **React Hook Form**
- **shadcn/ui**, **Radix UI** — Component primitives
- **Tailwind CSS** — Utility-first CSS
- **Recharts** — Composable charts
- **Vazirmatn Font** — Persian typography

---

## 📞 Support & Community

- **Issues**: [GitHub Issues](https://github.com/mohammadhossein-asadi/React-Admin-Dashboard/issues)
- **Discussions**: [GitHub Discussions](https://github.com/mohammadhossein-asadi/React-Admin-Dashboard/discussions)

---

<div align="center">

**Built with ❤️ for developers who build admin panels**

[🇬🇧 English](README.md) • [🇮🇷 فارسی](README.fa.md) • [⭐ Star us on GitHub](https://github.com/mohammadhossein-asadi/React-Admin-Dashboard)

</div>
