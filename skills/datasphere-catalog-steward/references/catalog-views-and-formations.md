# Catalog Views and Formations Reference (Unified Catalog, July 2026)

> Sources: SAP KBA **3764043** (29.07.2026, component **DS-CAT** — "Unified Cataloguing solution") and SAP Help "Governing and Publishing Data in the Catalog" (SAP Business Data Cloud, SHIP). The catalog is now **one shared component** between SAP Datasphere and the SAP Business Data Cloud (BDC) cockpit — what a user sees depends entirely on **where they access it from**.

## 1. The three catalog view types

| | **Single Catalog View** | **Central Catalog View** | **Formation-Based Catalog View** |
|---|---|---|---|
| Access point | Local SAP Datasphere (standalone setup, no BDC) | BDC cockpit | SAP Datasphere system inside a formation |
| Scope | Systems manually connected to the local DSP | Data products + assets from **all** formations and all source systems | Only systems in **that** formation (Formation 1 content invisible to Formation 2) |
| Metadata extraction | Configured **manually** | Managed centrally (view + synchronize all) | View/edit/sync only the formation's systems |
| Terms/KPIs/tags | Local governance as before | Create + publish centrally | Central-published items appear **read-only**; formation-local items can be created |
| Data products | — | View and **share** to SAP or external systems | View and **install** to a space in that formation's DSP |

**"Which view am I in?" triage:** accessed from BDC cockpit → central. Accessed from a DSP that belongs to a formation → formation-based. Standalone DSP, no formations → single. This determines what a steward can create, edit, or only read.

## 2. Formation rules (what can go where)

- A **formation** is a logical grouping of systems created in SAP BTP cockpit; formations are independent, no cross-formation communication.
- The **BDC cockpit is part of every formation**. Per formation: one SAP Datasphere, one SAP Analytics Cloud, one or more other SAP systems (e.g., S/4HANA), one or more partner systems (e.g., SAP Databricks).
- A given **DSP or SAC system can belong to only ONE formation**. S/4HANA and Databricks systems **can be in multiple formations**.
- **BW systems (incl. SAP Datasphere, SAP BW bridge; SAP BW/4HANA; SAP BW 7.5) cannot join formations** — they are connected **manually through a DSP system** in a formation, and appear view-only from the cockpit.

## 3. Connecting sources & metadata extraction

- Systems in a formation connect to the catalog **automatically** — but for each DSP and SAC system, an **authorized user must be set up for metadata extraction. If it isn't, NO metadata is extracted** (the #1 "why is the catalog empty" cause).
- Authorized user best practice: a dedicated viewer account with viewer privileges in all (or the intended subset of) spaces — use the predefined scoped role; a dedicated account avoids extraction breaking when a person leaves.
- Manual connection (standalone setups) happens on the **Metadata Extractions** page. Needs a global role with the relevant privileges — the BDC standard roles **Catalog Administrator + BD Viewer** together cover it.
  - DSP system identifier: System → About → **Tenant** field (auto-filled for the local system).
  - SAC (standalone case): the SAC tenant must share the **same SAML IdP / SAP Cloud Identity** as the DSP.
  - BW: only via a DSP system ("Connecting to BW Systems" in DSP help).
- Source systems on the Metadata Extractions page are grouped: **Assets and Data Products** (DSP systems — two entries per system: one assets, one data products), **Assets Only** (SAC, BW), **Data Products Only** (S/4HANA, Databricks). Cockpit can view+synchronize everything; a formation's DSP can view/**edit**/sync only its own formation's systems.

## 4. Publishing & visibility semantics (the governance core)

| Object | Publishing needed? | Visibility |
|---|---|---|
| **Tags** | **No** | Appear in the central view AND all formation views immediately |
| **Terms** | **Yes** | Unpublished = central view only; published = also in formation views (read-only there) |
| **KPIs** | **Yes** | Same as terms |
| **Glossaries** | (container for terms) | Central-created glossaries surface with their published content |
| **Assets** | Publish per formation | Published assets become discoverable to that formation's catalog users |

- Central-published terms, KPIs, and tags are **read-only in formation views**. Formation users assign them via the asset details page but cannot edit them.
- Formation-local terms/KPIs/tags can be created inside a formation view and live only there.
- **Steward implication:** decide deliberately where a term is authored. Enterprise-wide vocabulary → author + publish centrally (one definition, everywhere, protected). Business-area vocabulary specific to one formation → author in that formation. Avoid duplicating a central term locally — you'll create two sources of truth the UI won't reconcile.

## 5. Data products in the catalog

- Data products **start inactive**. They become **active** when Intelligent Content is installed / Data Packages are activated in the BDC cockpit.
- Active products: **share from the central view** to other systems, or **install to a space** from a formation view (into that formation's DSP only).
- Sharing targets from the BDC cockpit catalog (per KBA 3764043, 29.07.2026 — check the KBA for the current list): **SAP Customer Data Platform, SAP HANA Cloud, SAP Datasphere data composer, SAP Databricks, SAP Snowflake, SAP Business Data Cloud Connect.**
- This is distinct from the classic **Data Sharing Cockpit / marketplace** flow (see the Data Product Publisher skill) — that remains the path for listing curated products to consumers; the catalog handles BDC-formation data product distribution.

## 6. Supported asset object types (extracted per source)

- **SAP Datasphere:** Analytic Model, Data Flow, Graphical View, Intelligent Lookup, Local Table, Remote Table, Perspective, SQL View.
- **SAP Analytics Cloud:** Add-in Workbook, Analysis Workbook, Composite, Content Link, Dataset, Data Action, Insight, Model, Predictive Scenario, Story, Uploaded File.
- **BW systems (BW/4HANA, BW 7.5, BW bridge):** ADSO, ALVL (Aggregation Level), DEST (Open Hub Destination), DSUB (Data Subscription), DTPA (Data Transfer Process), ELEM (BW Query), FBPA (Open ODS View), HCPR (HANA CompositeProvider), IOBJ (InfoObject), RSDS (DataSource), TRCS (InfoSource), TRFN (Transformation).

## 7. Steward playbook additions

1. **Map your landscape first**: standalone or BDC? How many formations, which systems in each? This decides where every governance action happens.
2. **Audit authorized users** on every DSP/SAC source — extraction silently produces nothing without them.
3. **Central-vs-local authoring policy**: write it down (e.g., "finance vocabulary central; plant-local operational terms in Formation 2"). Enforce via periodic review of formation-local terms for candidates to promote centrally.
4. **Expect read-only questions**: "why can't I edit this term?" → it was published centrally; changes go through the central steward.
5. **BW caveat** in impact analyses: BW assets reach the catalog only through their DSP connection; if that DSP leaves the formation or the connection breaks, BW assets vanish from the formation view.
6. **Support incidents**: file catalog issues under component **DS-CAT**; data-product tenant-mapping issues under **BDC-TMAP-DSP**.
