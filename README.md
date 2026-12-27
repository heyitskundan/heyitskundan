<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Kundan Sinha · Full-stack engineering lead · 8+ years · Open to Lead / Staff roles" src="assets/header-light.svg" width="100%">
</picture>

<p>
  <a href="https://heyitskundan.com"><img src="https://img.shields.io/badge/Portfolio-24292F?style=flat&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/heyitskundan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:heyitskundan.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## About

Engineering lead with 8+ years of experience building B2B and healthcare software. Experienced in integrating with enterprise and clinical systems, including SAP, SuccessFactors, Workday, Coupa, HubSpot, Epic, OpenMRS, HL7 and FHIR.

- **Founding engineer at Visilant:** took a nonprofit eye-care platform from zero to **5 hospitals in 2 years**, multi-tenant, with HIPAA audit controls
- **Technical lead at Ziplyne:** 16-person team, Chrome extension platform used by **150K+ enterprise users**, through a SOC 2 audit

A few specifics:

- **Enterprise SaaS:** 30K+ of Ziplyne's users are at **Johns Hopkins**, across SAP, Workday, SuccessFactors, Coupa and ServiceNow
- **Identity and data:** SAML/OAuth2 SSO for 5 enterprise customers, and a Workday HR sync that scaled from 50K to **120K records**
- **Healthcare:** a REST API that replaced OpenMRS on a platform that has screened **50,000+ patients**, and an Epic SMART-on-FHIR prototype in the sandbox
- **Compliance:** owned the technical controls for a **HIPAA** audit and the AWS database controls for a **SOC 2** audit
- **AI tooling:** MCP servers, on-device speech-to-text and local-first apps

I'm open to Lead, Staff and senior full-stack roles, in any domain where the problems are interesting.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/impact-dark.svg">
  <img alt="150K+ users · 16-person team · 5 hospitals in 2 years · 50K+ patients screened on the platform" src="assets/impact-light.svg" width="100%">
</picture>

## Selected work

### Ziplyne: in-app guidance for enterprise apps, as a browser extension

Ziplyne puts step-by-step guides on top of other companies' enterprise apps. The hard part is knowing exactly which screen a user is on, when apps like SAP and ServiceNow change their URLs all the time and bury content in iframes and shadow DOM. I architected and built the platform and led the team behind it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ziplyne-architecture-dark.svg">
  <img alt="Ziplyne architecture: the Chrome extension's content script runs URL+ page identification and the selector engine, then shows the guide overlay. The extension background syncs guides with a Node.js API on AWS, signs users in through SAML (Okta, IBM Security Verify) or OAuth2 (Coupa), and BullMQ workers sync Workday users into the database." src="assets/ziplyne-architecture-light.svg" width="100%">
</picture>

- **Platform:** architected and built the platform API (Node.js, TypeScript), the admin dashboard and both Chrome extensions (creator and player), with LLM-drafted guide step text, plus a Pendo migrator for Pendo guides
- **URL+ page identification:** per-platform adapters for SAP (Fiori, Portal, ESS), Workday, SuccessFactors, Coupa and ServiceNow, including one built on SAP's internal navigation APIs, for **150K+ users** (30K+ at Johns Hopkins)
- **Selector engine and MV3:** migrated both extensions from Manifest V2 to V3 ahead of Chrome's deadline and rebuilt the selector engine to work across shadow DOM and nested iframes
- **Workday HR sync:** idempotent upserts, in-batch deduplication and diff-based group membership updates as BullMQ jobs, scaled from **50K to 120K** records
- **SSO for 5 enterprise customers:** SAML with Okta and IBM Security Verify, and OAuth2 client credentials for Coupa
- **SOC 2:** owned the AWS database controls, covering encryption at rest and in transit, and backups
- **Team:** technical lead and product owner for 16 people (5 engineers, 4 QA, 3 designers, 2 customer success, 1 PM)

<sub>Simplified view of the architecture.</sub>

### Visilant: a healthcare product from zero to 5 hospitals

I was the founding and only full-stack engineer on a team of 5, owning the React front end and the Node.js back end. The diagram shows the image pipeline next to a prototype Epic integration, which I built and ran against Epic's sandbox.

```mermaid
flowchart LR
  A["Visilant app<br/>React + Node.js"] -->|"JWT client assertion<br/>RS384 / JWKS"| B("Epic sandbox<br/>auth server")
  B -->|"access token"| A
  A -->|"FHIR R4 read / write"| C[("Epic sandbox<br/>FHIR API")]
  C --- D["Patient · Observation<br/>DiagnosticReport<br/>ImagingStudy · Media<br/>ServiceRequest"]
  A -->|"encrypted eye images"| M["Azure Functions"]
  M -->|"per-hospital storage"| S[("Hospital's own<br/>blob storage")]
```

- **Zero to 5 hospitals in 2 years:** the platform has screened **50,000+ patients** with partners including Aravind Eye Hospital and Dr. Shroff's Charity Eye Hospital
- **Backend:** built the REST API that replaced OpenMRS (Express, TypeORM, 40+ domain modules), most of the React web app's admin pages, and the rule-based clinical follow-up scheduler
- **Multi-tenant migration:** from a separate deployment per hospital to one system, with tenant checks on every request, a database-level guard against cross-tenant access, per-hospital token secrets and scripted hospital provisioning
- **Image pipeline:** encrypts each eye image and stores it in the hospital's own storage (Azure Functions), with an encrypted local cache for hospitals with unreliable connections
- **HIPAA audit controls:** PHI access audit logging linked to patient ID, and owned the technical controls for the platform's HIPAA audit
- **Monitoring:** per-hospital Sentry and an in-app bug reporter that creates GitHub issues
- **Epic prototype (sandbox):** a SMART-on-FHIR backend services client (RS384 client assertion, JWKS)

## Open source and side projects

- **[interop-gateway](https://github.com/heyitskundan/interop-gateway)**: SDK for connecting to hospital EHRs. SMART-on-FHIR auth, HL7v2 over MLLP, US Core validation, hash-chained audit log, MCP server with 15 scope-checked tools
- **[hl7-fhir-translator](https://github.com/heyitskundan/hl7-fhir-translator)**: deterministic HL7v2 to and from FHIR R4, with a field-level mapping trail
- **[cda-fhir-translator](https://github.com/heyitskundan/cda-fhir-translator)**: deterministic C-CDA 2.1 to and from FHIR R4
- **[whispr](https://github.com/heyitskundan/whispr)**: on-device push-to-talk speech-to-text in Python
- **[daylog](https://github.com/heyitskundan/daylog)**: a local-first activity tracker with on-device OCR
- **[BuildEMR](https://buildemr.in)** (personal venture, [public demo](https://demo.buildemr.in)): white-label, multi-tenant EHR (NestJS, Prisma, PostgreSQL row-level security, React) with 15 add-on modules including oncology and dialysis, a FHIR R4 API, a DICOM viewer, TOTP MFA and an append-only audit log. [Docs](https://docs.buildemr.in)

The three interop projects are published on npm.

## Experience

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
  <img alt="Intelehealth 2018 to 2020 · Ziplyne 2019 to 2026 · Visilant 2021 to 2026 · MSc Cardiff 2021 to 2023" src="assets/timeline-light.svg" width="100%">
</picture>

<details>
<summary><b>Ziplyne</b> · Software Engineering Lead, Full Stack · May 2019 to Jul 2026 · remote</summary>
<br>

- Joined as Full Stack Engineer in May 2019 and was promoted to lead in Jan 2022
- Technical lead and product owner of 16 people; owned the architecture
- Built the platform API, admin dashboard, both Chrome extensions, URL+, the Workday HR sync and SSO for 5 enterprise customers; owned the SOC 2 database controls
</details>

<details>
<summary><b>Visilant</b> · Founding Engineer · Aug 2021 to Jun 2026 · remote (contract)</summary>
<br>

- Sole full-stack engineer on a team of 5; owned the backend and the React front end
- Took the product from zero to live deployments at 5 hospitals in 2 years
- Built the REST API that replaced OpenMRS, the multi-tenant migration, the encrypted image pipeline, PHI audit logging and the HIPAA technical controls, and an Epic sandbox prototype
</details>

<details>
<summary><b>Intelehealth</b> · Full Stack Developer · Jul 2018 to Sep 2020 · Thane</summary>
<br>

- First engineer. Built the Angular front end of a telehealth doctor web app on OpenMRS (diagnosis, visit notes, referrals), from scratch
- Built the API for managing and downloading licence-keyed clinical protocol mindmaps
</details>

<details>
<summary><b>Cardiff University</b> · MSc Advanced Computer Science · 2021 to 2023</summary>
<br>

- Thesis: *Creating a User Interface for Virtual Assistants*, a COVID-advisory chatbot on IBM Watson Assistant and Cloudant
</details>

## Tech stack

**Languages**<br>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" title="TypeScript" alt="TypeScript" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" title="JavaScript" alt="JavaScript" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" title="Python" alt="Python" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" title="HTML5" alt="HTML5" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" title="CSS3" alt="CSS3" width="28" height="28">

**Front end**<br>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" title="React" alt="React" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/angular/angular-original.svg" title="Angular" alt="Angular" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/chrome/chrome-original.svg" title="Chrome Extensions (MV2 / MV3)" alt="Chrome Extensions" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bootstrap/bootstrap-original.svg" title="Bootstrap" alt="Bootstrap" width="28" height="28">

**Back end and data**<br>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" title="Node.js" alt="Node.js" width="28" height="28">&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-plain.svg"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original.svg" title="AWS" alt="AWS" width="28" height="28"></picture>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" title="PostgreSQL" alt="PostgreSQL" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg" title="MySQL" alt="MySQL" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" title="Redis" alt="Redis" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlite/sqlite-original.svg" title="SQLite" alt="SQLite" width="28" height="28">

**Identity, enterprise and AI**<br>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/okta/okta-original.svg" title="Okta (SAML SSO)" alt="Okta" width="28" height="28">&nbsp;
<img src="https://cdn.simpleicons.org/sap" title="SAP" alt="SAP" width="28" height="28">&nbsp;
<img src="https://cdn.simpleicons.org/openid" title="OAuth2 / OpenID" alt="OAuth2" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/claude/claude-original.svg" title="Claude Code / MCP" alt="Claude" width="28" height="28">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" title="Git" alt="Git" width="28" height="28">

**Also:** NestJS · Express · TypeORM · Prisma · Next.js · Go · Azure Functions · Docker · GitHub Actions · SAML SSO · OAuth2 · JWT/JWKS · TOTP MFA · BullMQ · Workday · SuccessFactors · ServiceNow · Coupa · HubSpot · Microsoft Dynamics · FHIR R4 · US Core · ABHA · HL7v2 · C-CDA · SMART-on-FHIR · Epic · OpenMRS · SOC 2 · HIPAA

---

<p align="center">Need someone who can own a product from the first commit to production? <a href="mailto:heyitskundan.dev@gmail.com"><b>Let's talk.</b></a></p>
