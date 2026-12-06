# Development and architecture

Updated: 28 October 2026. See [implementation status](implementation-status.md) and [admin workflow](admin-workflow.md).

## Stack and map

React 18, TypeScript, Vite 5, Tailwind/shadcn, React Router and Vitest; Vercel Node-style API routes; Supabase Auth/PostgreSQL/Storage; Resend; separate PayFast PDF commerce.

| Location                                                            | Responsibility                                                                                          |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `src/pages/Enrollment.tsx`                                          | Intake, submission overlay, upload retries and application receipt                                      |
| `src/pages/Admin.tsx`, `admin.css`                                  | Authenticated admin shell, reviews, invoices, payments and queue                                        |
| `src/components/admin/AdminPrimitives.tsx`                          | Brand, badges, modal/drawer focus handling, confirmations and private document viewer                   |
| `src/components/admin/NotificationQueue.tsx`, `AuditTrail.tsx`      | Waiting/completed message views, cancellation form and readable searchable audit history                |
| `src/lib/tuition-programme.json`                                    | Grade-specific enrollment programme display and tested billing seed definitions                         |
| `src/lib/admin-types.ts`                                            | Admin display types and non-authoritative fee preview                                                   |
| `api/enrollment*.ts`                                                | Intake validation, signed upload, stored-file verification and finalization                             |
| `api/admin/session.ts`                                              | Login/session/sign-out; no public admin signup                                                          |
| `api/admin/records.ts`                                              | Authorized snapshot, document signing and mutations                                                     |
| `api/admin/messages.ts`                                             | Authorized manual notification sending                                                                  |
| `api/admin/documents.ts`                                            | Authorized invoice/receipt PDF generation and private report downloads                                  |
| `api/_lib/admin.ts`                                                 | Auth validation, membership, same-origin protection, DB calls and cookies                               |
| `api/_lib/tuition-email.ts`                                         | Tuition messages, distinct from initial application emails                                              |
| `api/_lib/tuition-document.ts`, `tuition-document-data.ts`          | Branded PDFs and invoice/payment snapshot loading                                                       |
| `private/fonts`                                                     | Licensed static full-character-map PDF fonts; bundled into Vercel functions                             |
| `api/_lib/enrollment-emails.ts`, `email.ts`                         | Initial receipt/admin templates, claims and Resend helper                                               |
| `api/_lib/payment-details.ts`                                       | Bank details for tuition invoice/reminder emails; verify before enabling                                |
| `api/payfast`, `public/materials`, `private/materials`              | Existing independent PDF commerce                                                                       |
| `supabase/schema.sql`, `supabase/migrations`                        | Fresh bootstrap and reviewed existing-project updates                                                   |
| `src/test/admin-database.test.ts`                                   | Embedded PostgreSQL tests of real SQL invariants and permissions                                        |
| `src/test/admin-api.test.ts`                                        | API authorization and provider-boundary tests                                                           |
| `src/test/admin-documents-api.test.ts`, `tuition-documents.test.ts` | Private document access, report limits, embedded fonts, deterministic PDFs and email attachment content |
| `vercel.json`                                                       | Routing, private-file inclusion and admin security response headers                                     |

## Install and run

For a fresh checkout after the repository rename, use `/workspace/viva-tutorials-platform`. If you already have an existing checkout, keep using it and update its remote URL after the GitHub repository rename. Do not create a worktree unless requested. Validated runtime: Node 24.19.0/npm 11.9.0 (observed, not pinned). npm uses the committed package lock. Bun's legacy lock is retained; npm is the supported tested workflow. PGlite is a pinned development dependency for PostgreSQL-function tests; it is not an application database.

```bash
npm ci
npm run dev -- --host 127.0.0.1 --strictPort
```

Vite serves frontend pages on port 8080 but does not host `api/` routes or Vercel rewrites. `/admin` can render there, but authentication/data operations need the integrated runtime:

```bash
npx vercel dev
```

The Vercel CLI is not pinned in the manifest; project linking and account access may be required. Configure server bindings and apply migrations as described in [admin workflow](admin-workflow.md). Do not overwrite existing `.env.local` or expose server credentials with `VITE_`. Restart services for each new task; running processes are not snapshot state.

## Checks

```bash
npm test
npm run lint
npx --no-install tsc -p tsconfig.app.json --noEmit
npx --no-install tsc -p tsconfig.node.json --noEmit
npm run build
```

App checking covers browser code and test imports; Node checking covers `api/**/*.ts` and Vite config. There is no npm typecheck alias. PGlite tests run in a Node test environment with local Auth/Storage metadata stubs, exercise actual PostgreSQL functions, and never connect to Supabase. API/UI tests mock external services. Test clocks exist only inside isolated test databases.

The admin font is self-hosted through `@fontsource/plus-jakarta-sans`. Server PDFs use `pdf-lib`/`@pdf-lib/fontkit` with complete static TTFs under `private/fonts`, not language-specific web subsets. The checked-in licence/provenance explains regeneration. `vercel.json` includes the fonts and logo in both PDF-producing functions. Vite denies serving private files. No browser request contains the service key, and no external HTML-to-PDF service receives learner data.

The production build includes `scripts/prerender-route-metadata.mjs`, yielding 19 public route pages and a noindex 404. `/admin` is client-rendered from the SPA entry, protected by API authorization; it is not a publicly prerendered data page. Baseline build warnings include React SSR/useLayoutEffect, fetchPriority, stale Browserslist data and an esbuild shutdown cancellation diagnostic after completed prerendering. The validated build exits 0. Investigate any new nonzero exit rather than accepting warnings as success.

`npm run preview` does not host Vercel APIs. `npm run build:dev` does not execute the production `postbuild` lifecycle hook.

## Latest verification

The accounting release passed 119 tests across 15 files, both TypeScript targets, lint (zero errors; seven existing Fast Refresh warnings) and the production build (exit 0; the prerender warnings described above remain). This includes real PostgreSQL ledger/domain and atomic upgrade/rerun tests, financial input/PDF tests and accounting API authorization tests.

Accounting implementation: `api/admin/accounting.ts` handles authorized reads/writes, exports, private evidence and bearer-authorized scheduled work. `api/_lib/accounting-*` and `dispatch-tuition-message.ts` implement server validation, documents and outbox dispatch. `src/components/admin/FinanceWorkspace.tsx`, `AccountingForms.tsx`, `LearnerAccountControls.tsx` and `src/lib/accounting-*` provide the responsive UI. Six reviewed accounting migrations are consolidated into `docs/accounting-setup.sql`. Optional Supabase Cron setup is separate from the core migration; main financial automation remains disabled until configured in Finance Controls.

The accounting browser run additionally covered a cash receipt/available credit, activation, credit note, refund, paid supplier expense/private evidence, cash deposit, bank CSV import/match, ledger reports and real PDF/CSV downloads. Chromium checked every Finance section at mobile width. WebKit checked the Finance sections plus More/logout at 390×844, 320×568 and 568×320, and rejected signed-out finance reads. The accounting test guide records the expected synthetic balances.

An earlier isolated Chromium test used the actual admin HTTP handlers and actual PGlite SQL functions, with synthetic Auth/Storage and no external sends. It exercised branded desktop/mobile sign-in, navigation, the report viewer and authenticated download, preservation of an unsaved review note, confirmations, Grade 12 Sunday prorating, tuition-month invoice numbering, actual invoice/receipt PDF downloads, partial-payment activation blocking, full settlement, activation and sign-out/401. The follow-up Chromium and WebKit checks also exercised mobile More/logout dialogs at 320×568, 568×320, 390×844 and 768×1024, application/student separation, audited queue cancellation, retained receipt PDF bytes and readable searchable audit history. These use browser engines in the cloud, not a physical iPhone. This harness lived outside the checkout and is not a production demo-auth bypass. Downloaded PDFs were also rendered and their extracted text inspected; structural PDF validity alone does not prove readable glyphs.

## Testing boundaries

Enrollment browser checks exercised all five steps, overlay, desktop/mobile receipt and print output with mocked endpoints. Admin browser checks must similarly distinguish mocked Auth/data from live Supabase integration. No mocked test proves bank receipt, email inbox delivery, provider settlement, backup health or production access rules. Use the live synthetic checklist in the admin guide before release.

Do not log credentials, signed URLs, learner documents or complete request bodies in shared reports. Some older PDF handlers log recipient/provider details; review operational logging before broader production use.

## Parent portal release

See [parent-portal.md](parent-portal.md) for the current setup and test checklist. `/parent` is lazy-loaded, excluded from analytics and noindex/no-store. `api/_lib/parent-handler.ts` and `parent-auth.ts` handle Auth email links, identity binding, session renewal, authorized reads and private PDFs. A `/api/parent` rewrite dispatches through `api/admin/session.ts`, keeping the existing 12-function budget; the function bundles PDF assets. Parent/admin cookies and authorization remain separate. `ParentAccessControls.tsx` uses an authorized RPC through the existing records API. The parent migration is a separate transactional upgrade after accounting; the accounting bundle is intentionally unchanged.

Local verification covers real SQL family isolation, grants/revocation, financial snapshots and document boundaries; API tests cover email-only requests, one-use link exchange, no token exposure, refresh, CSRF and private PDFs. The isolated Chromium/WebKit run used actual HTTP handlers/SQL with synthetic Auth/Storage/email. It covered staff access enablement, email-link sign-in, sibling switching, finance/document downloads, foreign-family denial, expired access-token renewal, separate admin/parent sessions, logout, used-link recovery and mobile sections/dialogs. Live SMTP/redirect/bundled-file checks still require deployment verification.

Final parent release checks: 140 tests across 17 files; both TypeScript targets; lint with zero errors/seven existing warnings; production build exit 0. Browser/email/DB boundaries above still apply.

## Teaching foundation release

See [teaching-test-guide.md](teaching-test-guide.md). Three canonical 2026102716 migrations are combined by `scripts/sync-teaching-setup.mjs` into the SQL Editor upgrade and the fresh-schema teaching section. Classes, memberships, sessions, saved roster targets, private resource versions and audit history are service-only. `teaching-service.ts` handles authorized reads/writes/uploads/downloads; the existing records endpoint serves admin teaching; the existing session endpoint dispatches tutor requests. Role-specific parent/tutor cookies share email-link Auth utilities without sharing role grants. The 12-function hosting budget is preserved. Teaching actions do not post financial journals.

`TeachingWorkspace.tsx` supplies the select-first admin and tutor screens; `/tutor` is lazy-loaded, private/noindex and excluded from analytics. `ParentTeaching.tsx` independently fetches scoped attendance so finance remains available if the teaching upgrade is absent. Staff snapshot limits are explicit and per-session history can be retrieved independently. The shared Supabase Auth template now says Open my Viva portal for both parent/tutor callbacks.

Teaching release verification: 162 tests/19 files; both TypeScript targets passed; lint zero errors/seven existing warnings; production build exit 0. Actual API/SQL Chromium and WebKit flows passed with synthetic provider boundaries.


## Connected teaching release 2

See [connected-portals.md](connected-portals.md). Canonical migration `20261027163000_connected_portals.sql` is additive; regenerate the schema/complete SQL with `node scripts/sync-teaching-setup.mjs`. `/api/student` shares the existing session function through a rewrite and uses its own cookies, role checks and verified identity. Parent-assisted reads use the existing parent API plus a server-verified child ID. New table/RPC privileges remain service-only. Private files are never made public by uploading or assigning them; learner release is explicit per version/attachment.


## Academic workflow release

Canonical migration: `20261027164000_academic_workflow.sql`. Run `node scripts/sync-teaching-setup.mjs` after SQL edits to regenerate the fresh schema, combined setup and `docs/academic-setup.sql`. See [academic-workflow.md](academic-workflow.md) for capabilities and live acceptance. Academic handlers share the existing admin/session functions, use their established authentication and same-origin write checks, and pass trusted actor/audience to service-only RPCs. API body limits permit bounded written answers; files use private signed uploads and verified metadata with final deadline checks. Report PDFs use the existing bundled local fonts/logo; Vercel records/session function packaging includes these assets. All test identities/uploads are synthetic. Any isolated browser harness/test-clock endpoint is outside the checkout, never a deployed authentication bypass.

## Admin system oversight

`api/_lib/system-service.ts` serves authenticated `?system=health|settings` reads and same-origin system actions through the existing records route. `SystemWorkspace.tsx` renders both admin destinations. New system tables/functions are defined by `20261028010000_system_oversight.sql` and the complete SQL Editor file `docs/system-setup.sql`; neither is applied to a connected database by this coding session. New functions are service-role only and independently assert the verified admin/owner. Accounting observers record source and outcome without blocking established accounting if the optional observation migration is absent. See [setup and acceptance checks](system-health-and-settings.md).
