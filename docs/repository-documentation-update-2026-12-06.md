# Repository documentation update

Date: 6 December 2026  
Working branch: `docs/viva-tutorials-platform`  
Repository currently reported by GitHub: `VuyolwethuM6/viva-learning-hub`  
Intended repository name: `VuyolwethuM6/viva-tutorials-platform`

## Changes in this branch

### `README.md`

Reworked the repository landing page around Viva Tutorials as the education business and the integrated platform as its supporting technology.

The update:

- Clarifies that the platform is part of Viva Tutorials and is not a separate business or product.
- Explains the service, learner groups, subjects and published monthly tuition prices.
- Summarises the website, enrolment, student, parent, tutor, academic, finance, study-material and system-oversight workflows documented in the repository.
- Documents the current technology stack and repository structure.
- Adds local installation, runtime and quality-check instructions.
- Reorganises links to the existing architecture, setup, academic, teaching, finance and recruitment documentation.
- States the distinction between implemented code, local verification and live production acceptance.
- Removes the stale statement about successful contact-form submission analytics.
- Documents the removal of the Contact page/form and the existing WhatsApp redirect behavior.
- Retains the existing public website, enrolment, booking, Study Materials and WhatsApp destinations.

No application code, visual assets, branding, database schema, migrations, deployment settings or product workflows were changed.

### `docs/development.md`

Updated the isolated checkout guidance to use the intended repository directory name for a fresh checkout after the repository rename. Existing checkouts should be retained and their Git remote updated after the rename.

## Checks performed

- Confirmed the current repository identity, default branch and write permissions through the connected GitHub account.
- Read the existing README and development guide before editing.
- Inspected the repository tree and the portal interface guide to align the README with the documented application structure.
- Searched the repository for the old repository slug. Additional references remain in documentation and application links. They are deliberately not rewritten in this branch because GitHub still reports the old repository name. Update those URLs after the repository rename so links do not point to a repository path that does not yet exist.
- Changes were committed to a separate working branch, not directly to `main`.

## Outstanding work

1. Rename the GitHub repository from `viva-learning-hub` to `viva-tutorials-platform`.
2. After the rename, update remaining hard-coded GitHub URLs in documentation and application links to the new repository path. Check links that refer to the `work` branch separately because their branch validity is independent of the repository rename.
3. Review the final diff and merge the documentation branch.
4. Run the documented automated checks in a real checkout. The GitHub file-editing connection does not execute npm scripts, browser tests or deployment checks.
5. Confirm the live website and connected services separately. This documentation change does not deploy the application or run database migrations.

## Verification boundary

This report records repository edits and inspection only. It does not claim that the application test suite passed, that the production deployment changed, or that Supabase, Resend or PayFast integrations were tested.
