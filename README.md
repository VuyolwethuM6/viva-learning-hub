# Viva Tutorials

Viva Tutorials is a South African tutoring and learning-support service based in Mfuleni, Cape Town. We support Grade 8–12 learners through in-person tutoring in the local area and online learning across South Africa.

This repository contains the Viva Tutorials website and its integrated academic and business-management platform. The platform supports the delivery and administration of tutoring services. It is part of Viva Tutorials, not a separate product or business.

- Website: [vivatutorials.co.za](https://vivatutorials.co.za)
- Email: [info@vivatutorials.co.za](mailto:info@vivatutorials.co.za)
- WhatsApp: [+27 73 391 3206](https://wa.me/27733913206)
- Location: Mfuleni, Cape Town, South Africa

## What Viva Tutorials offers

- **One-to-one tutoring:** Individual academic support shaped around each learner's goals and areas for improvement.
- **Group learning:** Small-group classes and collaborative study.
- **Online and in-person sessions:** Local in-person support and online tutoring for learners elsewhere in South Africa.
- **Examination preparation:** Revision, practice questions, past papers and examination strategies.
- **Learning resources:** Supplementary notes, guides, practice questions and selected PDF materials.

Session formats, subjects and tutor availability depend on the programme and staffing.

## Subjects

Academic support is offered for Grade 8–12 learners in:

- Mathematics
- Mathematical Literacy
- Physical Sciences
- Life Sciences
- Accounting
- Geography
- Information Technology

Availability varies by grade, tutor and learning format.

## Tuition pricing

The current monthly subject-based fees are:

| Learner group | One subject | Two subjects | Three subjects |
| --- | ---: | ---: | ---: |
| Grades 8–9 | R350 | R600 | Not offered |
| Grades 10–12 | R500 | R800 | R1,100 |
| Matric Rewrite | R550 | R900 | R1,200 |

The enrollment and billing workflows apply programme-specific proration, payment and invoice rules. See [Admin workflow and tuition policies](docs/admin-workflow.md) before changing these rules.

## The Viva Tutorials platform

The platform brings key tutoring operations into one connected system. The repository includes:

- **Public website and enrolment:** Learner applications, document uploads and application receipts.
- **Administration:** Application review, learner records, account controls and operational oversight.
- **Student portal:** Timetables, sessions, learning materials, assigned work, submissions, feedback and academic progress.
- **Parent portal:** Linked learner access, attendance, academic information and family financial records.
- **Tutor portal:** Classes, sessions, attendance, teaching materials, assigned work and marking workflows.
- **Academic workflows:** Assessments, submissions, marking, review, publication and report generation.
- **Finance workflows:** Tuition invoices, payment records, receipts, family credits, expenses, reconciliation and reports.
- **Study Materials store:** Searchable resource catalogue and a separate PayFast-supported PDF purchase and delivery workflow.
- **System oversight:** Health checks, configuration and audited administrative controls.

The feature list describes code and workflows present in the repository. It does not mean every integration is enabled or that the deployed service has passed live operational acceptance.

## Technology

The current application uses:

- React 18 and TypeScript
- Vite
- Tailwind CSS and shadcn/ui
- React Router
- Vercel Node-style API routes
- Supabase Auth, PostgreSQL and Storage
- Resend for email
- PayFast for separate study-material purchases
- Vitest and PGlite for automated tests

The platform uses role-specific access and server-side authorization. Learner documents and teaching materials use private storage workflows. Do not expose service credentials in browser code or commit secrets to the repository.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/` | Website, portals, shared components and client-side logic |
| `api/` | Server-side API routes and supporting services |
| `supabase/schema.sql` | Fresh database schema |
| `supabase/migrations/` | Ordered database migrations |
| `docs/` | Setup, architecture, workflow and acceptance documentation |
| `public/` | Public website assets and materials |
| `private/` | Private assets used by server-side workflows |
| `scripts/` | Development and documentation generation utilities |

## Getting started

### Requirements

Use the Node.js and npm versions documented in [Development and architecture](docs/development.md). The validated environment recorded in that guide was Node 24.19.0 and npm 11.9.0. These are observed versions, not enforced version pins.

### Install dependencies

```bash
npm ci
```

### Run the frontend

```bash
npm run dev -- --host 127.0.0.1 --strictPort
```

The Vite development server serves the frontend. It does not host the Vercel API routes or Vercel rewrites.

### Run the integrated application

```bash
npx vercel dev
```

Server-side workflows require the appropriate environment variables, project configuration and database setup. Follow the relevant setup guides before testing authenticated or data-backed features. Do not overwrite an existing `.env.local` file or expose server credentials through `VITE_` variables.

## Quality checks

Run the checks below before submitting application changes:

```bash
npm test
npm run lint
npx --no-install tsc -p tsconfig.app.json --noEmit
npx --no-install tsc -p tsconfig.node.json --noEmit
npm run build
```

Read [Development and architecture](docs/development.md) for the purpose and limitations of each check. Local tests use synthetic data and mocked provider boundaries where documented. They do not prove live Supabase, Resend, PayFast, banking or production deployment behavior.

## Documentation

Start with the guide relevant to the work being performed.

### Application and architecture

- [Portal interface guide](docs/portal-interface.md): portal destinations, learner and parent experiences, navigation and interface acceptance checks.
- [Development and architecture](docs/development.md): stack, repository map, local setup, runtime commands and verification boundaries.
- [Implementation status and next work](docs/implementation-status.md): implemented areas, local verification evidence, known gaps and proposed priorities.
- [Platform audit](docs/platform-audit-2026-10-28.md): historical audit findings and recommendations.

### Academic and teaching workflows

- [Academic workflow](docs/academic-workflow.md): assignments, diagnostics, submissions, marking, review, publication, progress and report PDFs.
- [Connected portals](docs/connected-portals.md): student access, timetable, tutor planning, materials and portal integration.
- [Teaching test guide](docs/teaching-test-guide.md): classes, sessions, attendance, tutor access and teaching materials.
- [Parent portal](docs/parent-portal.md): guardian access, learner records, finance information and private documents.

### Administration and finance

- [Admin workflow](docs/admin-workflow.md): account authorization, enrolment decisions, tuition policies, migrations and end-to-end checks.
- [Accounting test guide](docs/accounting-test-guide.md): receipts, credits, expenses, reconciliation, reports and scheduled work.
- [Accounting design](docs/accounting-design.md): financial workflow design and controls.
- [System Health and Settings](docs/system-health-and-settings.md): health checks, owner controls, closure dates, permissions and audit history.
- [High-priority recovery guide](docs/high-priority-recovery.md): recovery controls and required SQL update.

### Setup and database

- [Supabase setup](docs/supabase-setup.md): environment requirements, database drift and controlled integration checks.
- [Academic setup SQL](docs/academic-setup.sql)
- [Teaching setup SQL](docs/teaching-setup.sql)
- [System setup SQL](docs/system-setup.sql)
- [Accounting setup SQL](docs/accounting-setup.sql)

### Recruitment module

The repository also contains a recruitment workflow module and its supporting technical documentation. Its implementation and operational readiness have separate acceptance requirements.

- [Recruitment architecture](docs/recruitment/architecture.md)
- [Recruitment implementation report](docs/recruitment/implementation-report.md)
- [Recruitment production installation guide](docs/recruitment/production-installation/README.md)

## Study Materials

The Study Materials catalogue supports search and filters for grade, subject, exam sitting and free or paid resources. The documented catalogue contains six Grade 12 Mathematics PDFs, four free and two paid. The paid resources are listed at R299 and R399.

The PayFast notification handler validates payment before attempting PDF delivery by email. Live payment and delivery behavior still requires deployment verification. This resource purchase flow is separate from tutoring enrolment and tuition payments. A parent or guardian should manage enquiries and purchases for learners under 18.

## Enrolment and support

- [Enrol with Viva Tutorials](https://vivatutorials.co.za/enroll)
- [Book a session](https://calendar.app.google/k1hbyKuD97U5g1Vf7)
- [Browse Study Materials](https://vivatutorials.co.za/study-materials)
- [Contact via WhatsApp](https://wa.me/27733913206)

The former Contact page and its form API have been removed. Existing `/contact` links redirect to WhatsApp. The separate subject-resource request API remains in the application.

## Analytics

Google Analytics loads when `VITE_GA_MEASUREMENT_ID` is configured. Set the variable in the local environment or deployment configuration. Use `.env.example` for variable names and preserve existing local environment settings.

The application tracks page views, external link clicks, phone and email clicks, and resource downloads. Contact-form submission tracking is no longer applicable because the Contact form was removed. Review the site's privacy disclosures and analytics behavior before enabling tracking. Browser privacy tools and blocking extensions affect measurement.

## Project status and deployment boundary

The repository contains substantial application functionality and automated local verification. The documentation distinguishes implemented code, locally verified behavior and production acceptance. In particular:

- Local database tests use embedded PostgreSQL and synthetic data.
- API and UI tests mock external services where stated.
- Browser checks described in the documentation use isolated test environments, not a physical device or the live production database.
- Live Supabase migrations, authentication, email delivery, PayFast settlement and production configuration require separate verification.
- Scheduled billing and message dispatch are disabled until explicitly configured.

Do not treat a passing local test suite as proof of production readiness. Follow the acceptance checklist for the relevant workflow before enabling it for real learners or families.

## Contributing and change safety

Before changing a workflow:

1. Read its setup and acceptance guide.
2. Check the implementation-status document for known gaps.
3. Preserve role boundaries, private document access and server-side authorization.
4. Update relevant tests and documentation with the code.
5. Run the quality checks above.
6. Record any live integration or deployment checks that remain outstanding.

Avoid unrelated redesigns or changes to the existing Viva Tutorials visual identity when working on backend, documentation or workflow tasks.
