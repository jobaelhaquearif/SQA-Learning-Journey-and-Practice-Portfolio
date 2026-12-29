# Portfolio Curation & Source Audit

This note records how the supplied coursework and project archives were organized for the public portfolio.

## Consolidation decisions

| Source material | Portfolio decision | Reason |
|---|---|---|
| Modules 01–06 PDFs | Keep under the existing AI-SQA-Assignments module structure | Sequential foundational coursework |
| Module 07 Restful Booker files | Keep as a separate API practice project | Distinct API target and Postman/Newman workflow |
| Module 08 Selenium report | Keep as a dedicated module entry | Distinct Selenium automation exercise |
| Module 09 Sauce Demo Playwright report | Keep in the existing Playwright POM repository | Dedicated POM/data-driven automation project |
| Module 09 Demo Web Shop current ZIP | Keep in the existing DemoWebShop repository | Separate application and test scope |
| OLD Module 09 Demo Web Shop ZIP | Do not use as canonical source | Generated dependencies/reports and zero-byte source placeholders |
| Playwright one-page GitHub-link PDF | Do not index as a separate project | Duplicate pointer to the full Module 09 report |
| Module 12 report | Keep as a dedicated module entry | Smoke, sanity, regression and exploratory testing |
| Module 13 PDF and DOCX | Treat as one deliverable | Same assignment in two formats |
| Module 14 | Retain existing Jira + Trello project | Already documented |
| ProtoShop Form Practice report and three screenshots | Add a separate project summary | 48-case SRS-driven functional/NFR test effort |
| BolunBD report and Postman evidence ZIP | Consolidate under the existing BolunBD-SQA-Assignment repository | Avoid a duplicate project folder; update the existing README and evidence notes instead |

## Important scope boundaries

- Modules 10 and 11 were not supplied in the reviewed materials; no project entries were invented.
- The 20-slide Manual Testing & AI-Assisted Bug Analysis deck is class learning material, not an authored project deliverable.
- Historical PASS counts are attributed to submitted reports, not to fresh executions in this curation session.
- Public materials must exclude student IDs, phone numbers, credentials, tokens, customer data and employer-confidential information.

## Duplicate and archive handling

- The old and current Demo Web Shop ZIPs were compared. The old archive contains generated dependencies/reports and several zero-byte code/data files; the newer archive contains populated test/page-object files, package configuration, test data and a README. The newer archive is the preferred source.
- The Playwright one-page GitHub-link PDF is a pointer to the full Module 09 report and is not indexed as a separate project.
- The Module 13 PDF and DOCX are two formats of the same assignment, not two projects.
- The BolunBD evidence archive contains 68 PNG files, with one exact byte-identical duplicate. The existing BolunBD repository already contains the report and raw archive; its README now warns that screenshots and the original report need privacy review before public portfolio use.

## Verification status

This curation pass reviewed uploaded document text, selected rendered pages, screenshots, ZIP structures and key configuration files. It did not run Playwright, Selenium, Postman/Newman or Jira workflows. Existing test outcomes are attributed to the submitted reports unless a fresh run is explicitly documented.
