# Ahmed Rustam

**Dynamics 365 F&O developer.** I build X++ solutions for finance and operations: data entities, batch jobs, approval workflows and SSRS reports.

✉️ [work.ahmedrustam@gmail.com](mailto:work.ahmedrustam@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/ahmedrustam) · 📍 Haripur, Pakistan

---

## 🚀 Featured work

**VSI Asset Management System** — a D365 F&O app for the full life of assets and software licenses: requests, approvals, seat allocation, maintenance and audits. 90 X++ classes, 4 batch processes, 7 SSRS reports.

**Sales Order Integration & Batch Framework** — a DMF data entity and a coordinator–worker batch design that takes sales orders from creation to invoice posting in parallel, with row locking to stop duplicates.

```mermaid
flowchart LR
    S[Staging rows] --> C[Coordinator]
    C --> W1[Worker 1]
    C --> W2[Worker 2]
    W1 --> P[Confirm, pack, invoice]
    W2 --> P
    P --> L[(Orders posted<br/>no duplicates)]
```

**[dynamics365-fo-developer-handbook](https://github.com/Arckx/dynamics365-fo-developer-handbook)** — a 35-chapter technical guide to D365 F&O development, with exercises, cheat sheets and CI/CD templates.

**[d365fo-samples](https://github.com/Arckx/d365fo-samples)** — small X++ samples you can copy: a SysOperation batch, a staging data entity and an extension pattern.

---

## 🧰 Tools

`X++` · `D365 F&O` · `DMF` · `SysOperation` · `SSRS` · `ERPNext` · `Python` · `SQL` · `Git`

---

## 💼 Experience

- **Systems Limited** — D365 F&O Technical Intern · Jun 2026 – present
- **UniVenture Solutions** — ERPNext consultant, then trainee developer · Jul 2024 – Sep 2025

---

## 📌 Now

Adding to the D365 F&O handbook and going deeper into extensibility patterns.
