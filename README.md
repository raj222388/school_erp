# SchoolERP Pro

[![Build and quality checks](https://github.com/raj222388/school_erp/actions/workflows/ci.yml/badge.svg)](https://github.com/raj222388/school_erp/actions/workflows/ci.yml)

A **development prototype**, not a production-ready student information system. Built with Next.js 14, TypeScript, Supabase and Tailwind CSS to explore school-management workflows.

> **Important:** Use only synthetic demonstration records in an isolated development environment. Do not deploy this prototype with real student, parent or teacher data. Authentication and database authorization are separate concerns; the current access-control configuration needs a security and privacy review before production use.

## Application features

- Sign-in and an administration dashboard
- Student and teacher record screens
- Photo upload interfaces
- Digital ID card and QR-code prototypes
- Search and responsive navigation

These features describe the source and UI, not a claim that authorization or data privacy is production-ready.

## Technology and structure

| Area | Implementation |
|---|---|
| Frontend | Next.js App Router, TypeScript and Tailwind CSS |
| Data and authentication | Supabase client/server integration |
| UI components | Sidebar, QR display, image upload and confirmation dialog |
| Application routing | `app/`, with an administration layout and profile views |
| Configuration | `lib/supabase/`, `.env.example`, and development schema |
| Data types | `types/` |

## Local development

Clone and install locked dependencies:

```bash
git clone https://github.com/raj222388/school_erp.git
cd school_erp
npm ci
cp .env.example .env.local
```

Configure a separately provisioned development Supabase environment with synthetic data only. Review database and storage policy configuration before connecting the application; never use production credentials or real school records for this prototype.

```bash
npm run dev
```

The development server is normally available at `http://localhost:3000`.

### Quality checks

```bash
npm run build
npm run lint
```

The [GitHub Actions workflow](https://github.com/raj222388/school_erp/actions/workflows/ci.yml) runs locked dependency installation, build and lint checks. See the workflow results for current status. Build success alone is not a security verification.

## Before considering production deployment

- Review and validate database and storage authorization using role-specific access tests.
- Limit access to sensitive records and media to authorized users only, with least privilege.
- Validate authentication, session handling, and application authorization separately.
- Use school-scoped permissions and verify isolation if adapting the prototype for multiple schools.
- Review privacy requirements and test with synthetic records before considering real data.

## Status

Development prototype. Security remediation, backend validation and end-to-end testing remain outstanding.

[Developer profile](https://github.com/raj222388)
