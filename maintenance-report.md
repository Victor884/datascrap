## Daily maintenance report

- Baseline verification: lint skipped (not configured); test skipped (not configured); build skipped (not configured)
- Opportunity: The root README.md contains hardcoded Windows-specific absolute paths in the 'Como rodar' section (e.g., 'cd C:\\Users\\joao.vieira\\Documents\\scrap\\apps\\api'), which are not portable and do not match the relative path structure used in the project's docker-compose.yml and other documentation. This creates confusion for contributors using different operating systems or directory structures.
- Planned change: README.md
- Expected impact: Improves portability and consistency of documentation across different development environments, reducing friction for new contributors and aligning with the relative path conventions already used in docker-compose.yml and the apps-level README files.
- Candidate verification: lint skipped (not configured); test skipped (not configured); build skipped (not configured)
- Files changed: 
- Commit: docs: use relative paths in root README run instructions
