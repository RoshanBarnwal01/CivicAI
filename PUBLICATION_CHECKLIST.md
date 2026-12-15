# Public GitHub Publication Checklist

## Before making the repository public
- [ ] Confirm every team member agrees to public publication of the shared project materials.
- [ ] Use the public report in `docs/`, not the original college submission PDF.
- [ ] Check screenshots for personal data, real credentials, email addresses, tokens or private records.
- [ ] Remove `.env` files, API keys, passwords, database connection strings and access tokens.
- [ ] Do not upload real citizen complaint data or personal location data.
- [ ] Confirm that images, logos, diagrams and third-party materials may be redistributed.
- [ ] Confirm the AI status is described as partially implemented.
- [ ] Reconcile the original report's AI status table before publishing an updated report.
- [ ] Add actual source code only after checking it for secrets and private configuration.
- [ ] Add setup instructions only after verifying them on a clean environment.

## Important
The public PDF is a documentation copy. Its AI status cells on the system-modules and feature-status pages have been updated to “Partially implemented” to match the team's current clarification. It omits the original cover, certificate, declaration and named team-contribution appendix to avoid publishing student identifiers and personal academic details. It retains the report's technical chapters and references.

The project report's prototype screenshots may contain demonstration account names or sample records. Inspect them before publication and replace them if they contain real personal information.

## Suggested first commit message
`docs: publish Civic AI project overview and roadmap`
