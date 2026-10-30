# Paulo Nascimento

Director of Analytics working in healthcare procurement, clinical engineering, and operational finance. My work spans domain analysis and product engineering, including data models, import pipelines, APIs, frontend workflows, testing, deployment, and day-to-day operations. Main current project: BiotraxIQ, a clinical engineering intelligence platform for health systems.

[LinkedIn](https://www.linkedin.com/in/paulo-nascimento9596/) · [Email](mailto:paulo@pnascimento.dev) · New Jersey, USA

## Current projects

### BiotraxIQ

*Production deployment · Private source · Demo by request*

BiotraxIQ is a clinical engineering intelligence platform for hospital finance, procurement, and HTM teams. It brings RFP bids, medical equipment inventories, CMMS work orders, AP and PO spend, and service contracts into one governed workspace.

The RFP workflow normalizes different pricing models, finds hidden cost and scope risk, applies evidence-aware scoring, and models multi-year TCO. The inventory and equipment workflows cover device classification, EM risk, ghost assets, work-order matching, reliability, lifecycle, and capital planning. Financial and contract workflows connect spend, coverage, terms, clauses, and source-grounded redlines to reporting.

Ask BiotraxIQ provides workspace-scoped chat and MCP access across inventory, equipment, spend, contracts, and TCO. Results retain provenance, and missing evidence remains explicit instead of turning into a zero or a guessed answer.

`Python` · `FastAPI` · `PostgreSQL` · `Next.js` · `TypeScript` · `MCP` · `Vercel` · `Render`

[Product overview](https://github.com/pnascimento9596/biotraxiq-overview) · [Open BiotraxIQ](https://biotraxiq.vercel.app/) · [Request a demo](mailto:paulo@pnascimento.dev)

### AP Audit Portal

*Production deployment · Private source · Public product overview*

AP Audit Portal is a multi-tenant accounts payable audit platform for healthcare organizations. It supports separate operator and client workflows for audit periods, credits, invoice validation, W-9 remediation, remittances, collections, and supporting documents.

Spreadsheet imports use preflight checks, reusable mappings, anomaly handling, provenance records, idempotency controls, and transactional reconciliation. Role-specific task queues are derived from the underlying audit records. Remittance matching keeps exact matches, suggestions, ambiguous rows, and unmatched work separate so an operator can see what still needs judgment.

The portal also covers collection reversals and source attribution, recovery dashboards, CFO evidence exports, signed document delivery, tenant isolation, structured audit history, and guarded release and restore workflows.

`Next.js` · `React` · `TypeScript` · `Drizzle` · `Neon PostgreSQL` · `Cloudflare R2` · `Vercel`

[Product overview](https://github.com/pnascimento9596/ap-audit-portal-overview)


## Open source and public work

- [cron-status-alert](https://github.com/pnascimento9596/cron-status-alert) is a Hermes Agent plugin that sends a Discord message when a cron delivery fails or runs overdue.
- [equipcost-forecast](https://github.com/pnascimento9596/equipcost-forecast) covers biomedical equipment lifecycle forecasting, failure curves, NPV and TCO repair-versus-replace analysis, and fleet replacement planning.
- [medspend-normalize](https://github.com/pnascimento9596/medspend-normalize) is a multi-ERP healthcare spend pipeline with vendor resolution, anomaly detection, facility comparison, lineage, an API, and a CLI.
- [ghost-asset-detector](https://github.com/pnascimento9596/ghost-asset-detector) uses seven explicit inventory signals to flag likely ghost assets and explain the classification.
- [ortho-implant-benchmarking](https://github.com/pnascimento9596/ortho-implant-benchmarking) cross-references purchase and catalog data, ranks price opportunities, and produces reports and visualizations.
- [healthcare-spend-dashboard](https://github.com/pnascimento9596/healthcare-spend-dashboard) is a Streamlit and Plotly exploration of synthetic procurement data across categories, vendors, facilities, contract mix, and PPI spend.

Recent upstream work includes statistical comparison and evaluator reliability features in [EvalTrust](https://github.com/k-dickinson/evaltrust), plus asynchronous task cleanup in [RepoPrompt Community Edition](https://github.com/repoprompt/repoprompt-ce). Also contributions to Hermes Agent by Nous Research (https://github.com/NousResearch/hermes-agent).

## Contact

[LinkedIn](https://www.linkedin.com/in/paulo-nascimento9596/) · [paulo@pnascimento.dev](mailto:paulo@pnascimento.dev)
