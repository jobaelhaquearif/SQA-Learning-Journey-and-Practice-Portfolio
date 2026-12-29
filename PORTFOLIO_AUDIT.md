# Portfolio Curation & Source Audit

This note records how the supplied coursework and project archives were organized for the public portfolio.

## Consolidation decisions

| Source material | Portfolio decision | Reason |
|---|---|---|
| Modules 01–06 PDFs | Keep under the existing AI-SQA-Assignments module structure | Sequential foundational coursework; avoid separate repositories for each PDF |
| Module 07 Restful Booker files | Add a dedicated module index | Distinct API target and Postman/Newman workflow |
| Module 08 Selenium report and scripts | Add a dedicated module index | Distinct Selenium automation exercise |
| Module 09 Sauce Demo Playwright report | Keep in the existing Playwright POM repository | Dedicated POM/data-driven automation project |
| Module 09 Demo Web Shop ZIP (current) | Keep in the existing DemoWebShop-Playwright-API-Automation repository | Separate application and test scope from Sauce Demo |
| OLD Module 09 Demo Web Shop ZIP | Do not use as the canonical source | Contains generated dependencies/reports and multiple zero-byte source placeholders; current ZIP has populated source files |
| Playwright one-page GitHub-link PDF | Treat as a duplicate pointer document, not a separate portfolio project | The full Module 09 report already contains the repository link |
| Module 12 report | Add a dedicated module index | Smoke, sanity, regression and exploratory testing |
| Module 13 report and DOCX in ZIP | Use one canonical Module 13 summary | The PDF and DOCX are two formats of the same assignment; do not publish both as separate projects |
| Module 14 | Retain existing Jira + Trello project and evidence index | Already documented in the portfolio |

## Important scope boundaries

- Modules 10 and 11 were not supplied in the reviewed upload set, so no project entries were invented for them.
- The 20-slide Manual Testing & AI-Assisted Bug Analysis presentation is class learning material, not an authored project deliverable. It is not presented as the maintainer's original work.
- The Testing Types report and Module 12 assignment overlap in smoke/sanity/regression/exploratory concepts, but they are separate submitted deliverables. They remain separately described only where their scope differs.
- Historical PASS counts are identified as reported results, not as fresh executions in this curation session.
- Public materials should exclude student IDs, phone numbers, credentials, tokens, customer data, and employer-confidential information.

## Duplicate and archive handling

No existing GitHub repository or source project was deleted. The old and current Demo Web Shop ZIPs were compared: the old archive contains several zero-byte code/data files and generated folders; the newer archive contains populated test/page-object files, package configuration, test data, and a README. The newer archive is therefore the preferred source if a future code refresh is needed.

The uploaded Playwright_POM_Assignment_Github_link.pdf is a one-page pointer to the full Module 09 report, so it is not indexed as a separate project.

## Verification status

This curation pass reviewed document text, selected rendered pages, ZIP directory structures, and key project configuration files. It did not run the Playwright, Selenium, Postman/Newman, or Jira workflows. Existing test outcomes are attributed to the submitted reports unless a fresh run is explicitly documented.
