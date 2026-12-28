<div align="center">

# Muhammad Waqas
`Python` · `FastAPI` · `TypeScript` · `React` · `PostgreSQL` · `Kubernetes`

**Senior Software Engineer** — enterprise workflows, locking & concurrency, document pipelines  
[LinkedIn](https://www.linkedin.com/in/muhammad-waqas-41635b288) · [Email](mailto:abdullahwaqas22@gmail.com) · `itzwoki`

</div>

### Systems I've Owned
* **Document Engine (Lead):** Multi-format generation & manipulation (PDF, DOCX, HTML, text) — dynamic templates, form edits, annotations, watermarks, bookmarks, S3 storage.
* **Legacy VM → Kubernetes:** Cut complex PDF-conversion infra spend by **$2,000/mo**; wired Grafana error observability.
* **FinTech Rules & Concurrency:** PostgreSQL range-conflict checks, advisory locking, priority matching, transactional subsidy replacements, batch reads[cite: 4].
* **Multi-Tenant Platform:** Auth/UMS, Index config engine, RBAC, Salesforce-integrated quoting (**Link**), BMW finance flows (**LANE**)[cite: 4].

### Mental Model (Simplified)
```mermaid
flowchart LR
  UI[React / TS Quoting & Portals] --> API[FastAPI / Async Services]
  API --> PG[(PostgreSQL + Locks & Range Rules)]
  API --> R[(Redis Cache)]
  API --> DOC[Doc Pipeline: PDF/DOCX/HTML]
  DOC --> S3[(AWS S3)]
  DOC --> K8S[Kubernetes + Grafana]
