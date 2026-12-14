# VillageOps — نظام إدارة القرى السياحية

**VillageOps** is an open-source, Arabic-first (RTL) management system for tourist
villages and residential resorts: units, owners, maintenance fees, payments,
balances, and service requests — in one lightweight web app that a small
management team can run without a big IT department.

> نظام مفتوح المصدر لإدارة القرى السياحية والمنتجعات السكنية: الوحدات،
> الملّاك، رسوم الصيانة، المدفوعات، الأرصدة، وطلبات الخدمة — في تطبيق ويب
> خفيف بالعربية أولًا، تقدر تديره إدارة صغيرة من غير قسم IT كبير.

## Why this exists

Tourist-village management in Egypt and the wider Arabic-speaking region still
runs largely on spreadsheets and paper ledgers. Owners ask one question over
and over — *"what is my balance?"* — and staff answer it by hunting through
files. VillageOps was built to answer that question instantly and accurately,
from a single source of truth.

The system this project is derived from runs in production today for a real
tourist village with **1,300+ units**, where it tracks owner balances,
payments, and requests daily. This repository is the open-source core of that
system, cleaned of all production data, so other villages and small resort
operators can use and improve it.

## Features

- **Units registry** — every unit with its owner, type, area, and status.
- **Owner balances** — charges (maintenance fees, utilities, services) minus
  payments, computed live per unit. No stale spreadsheet totals.
- **Payments ledger** — dated payment records with method and reference.
- **Service requests** — owners submit maintenance/service requests; staff
  track them to completion.
- **Review window for spreadsheet updates** — when the accountant uploads an
  updated sheet, old vs. new values are shown line by line for approval
  before anything is accepted. *(Design pattern documented in
  [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).)*
- **Arabic RTL first** — the whole UI is designed right-to-left, with
  Egyptian-Arabic-friendly labels.
- **Runs anywhere** — the demo is a single static HTML file with
  `localStorage` persistence. The production architecture (Supabase +
  Cloudflare Workers) is documented for teams that need multi-user sync.

## Quick start

Open `index.html` in any modern browser. That's it — no build step, no
server. The demo ships with clearly fictional sample data so you can explore
the dashboard, add units, record payments, and watch balances update.

To reset the demo data, clear the site's local storage or use the
"استعادة البيانات التجريبية" (restore sample data) button in the app.

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the production design:
a static admin app + owners portal, a diff-based sync layer to Supabase
(Postgres + Row Level Security + Realtime), published per-unit balances, and
scheduled backups on Cloudflare Workers.

## Roadmap

- [ ] Extract the sync layer into a reusable module with tests
- [ ] Owners portal as a separate open-source package
- [ ] Excel import/export with the review-window approval flow
- [ ] Push notifications for payment confirmations and request updates
- [ ] English UI toggle

## Contributing

Issues and pull requests are welcome — especially from people running
villages, compounds, or HOAs in Arabic-speaking countries. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Maintainer

Built and maintained by **Osman Ahmed** (Marsa Matrouh, Egypt), who founded
and runs the data department of a tourist-village management company and
develops this system as part of that work.

## License

[MIT](LICENSE)
