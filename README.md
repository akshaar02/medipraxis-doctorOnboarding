# MedVerify Platform

Doctor onboarding and credential verification platform. Doctors register,
submit their license documents, and go through an automated + manual
screening process before being approved onto the system.

## Apps

| App | Description | URL |
|-----|-------------|-----|
| `apps/web` | Doctor-facing portal — onboarding wizard, status tracker, profile dashboard | medverify.app |
| `apps/admin` | Admin portal — review queue, verification decisions, analytics | admin.medverify.app |

## Packages

| Package | Description |
|---------|-------------|
| `packages/ui` | Shared React component library |
| `packages/types` | Shared TypeScript interfaces and Zod validation schemas |
| `packages/utils` | Date helpers, risk scoring, license number formatters |
| `packages/supabase` | Typed Supabase client and auto-generated DB types |

## Tech stack

- **Frontend** — React 18, Vite, TailwindCSS, shadcn/ui, React Query, Zod
- **Backend** — Supabase (Postgres, Auth, Storage, Edge Functions)
- **Monorepo** — Turborepo, pnpm workspaces
- **CI/CD** — GitHub Actions → Vercel (web/admin) + Supabase CLI
- **Notifications** — Resend (email), Twilio (SMS)
- **Document AI** — AWS Textract (OCR for license documents)

## Getting started

See [docs/local-setup.md](docs/local-setup.md).

## Environment variables

Copy `.env.example` to `.env.local` in each app and fill in:

\`\`\`
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
RESEND_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
AWS_TEXTRACT_ACCESS_KEY=
AWS_TEXTRACT_SECRET_KEY=
\`\`\`

## Contributing

Branch off `main`, open a PR, pass CI. Migrations require a second reviewer.
