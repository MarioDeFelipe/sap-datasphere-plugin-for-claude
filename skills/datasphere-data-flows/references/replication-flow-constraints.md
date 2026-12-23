# Replication Flow Constraints & Limitations

> **Source:** SAP Note **3297105** — *Important considerations for SAP Datasphere Replication Flows*, Version **28**, released **22.05.2026**. This is the authoritative list of known feature constraints and workarounds for creating, deploying, and running replication flows.
> Companion notes: ABAP source considerations **SAP Note 2890171**; compatibility-view restriction **SAP Note 3376283**; ODP/InfoCube key restriction **SAP Note 2834352**; `Initial and Delta` always-active job **SAP Note 3481365**.

## Hard limits

- **Max 500 replication objects per replication flow.**
  - *Workaround:* split into multiple flows with the same settings, each ≤ 500 objects.
- **Deployment is blocked while a flow is running.**
  - *Workaround:* stop the flow before deploying.
- **No object-level restart/resume after completion, failure, or user-pause.** Once a flow has completed, failed, or been paused, you cannot restart/resume at the individual replication-object level.

## Schema / structural changes

- **Structural changes to source objects are not supported** while the object stays in the flow. The source schema change must remain compatible with the target (e.g. a new source column must also be added to the target table).
- **Workaround to apply a structural change:**
  1. Remove the changed replication object from the flow.
  2. Deploy the flow (object is removed).
  3. Add the same replication object back.
  4. If source/target names differ: select the object in the editor → **Map to existing target** to fetch the target schema metadata.
  5. Deploy again — only the changed object is re-loaded (a fresh initial load runs for it).
  - **Supported structural changes via this workaround:** new columns, removed columns, changes to compatible data types, adding a primary key.

## Source object restrictions

- **No reuse of the same source/target objects within one connection.** *Workaround:* create a new connection and define a new flow on it.
- **Not supported as source:** HANA virtual tables; SAP Datasphere OpenSQL schema; tables/views accessed via **synonyms**; **database views** (including SAP HANA calculation views).
- **Tables with compatibility views** cannot be used as source or target (SAP Note 3376283).
- **No primary key:** replication of source objects without a primary key is only supported for **CDS views** and **ODP-based** sources.
- **LOB columns** (large objects, and all LOB-like columns from any source) are **not replicated** — the UI auto-excludes them.
- **ABAP INDX-like cluster tables** (e.g. STXL, PCL1): only **STXL** can be declustered; all others keep data in **RAW** format.

## Target / format restrictions

- **JSON target file type:** `RECORDS` orient supported; `VALUES` orient **not** supported.
- **`decfloat` columns:** custom mapping via *Edit content* in the mapping dialog is **not supported**.

## Filtering restrictions

- **ABAP sources** — filtering not supported on these data types: `D16R`, `D34R` (binary floats), `LRAW`, `RAW`, `LCHR` (>5000), `STRG`, `RSTR`, `STRING` (>5000).
- **Azure SQL database** — filters not supported on `BINARY` / `VARBINARY`. *Workaround:* filter outside the flow (on source or target system).
- **SLT source filters:** a filter on a **non-key field** does not apply to deleted/archived data; a filter on a **cluster table** does not apply to deleted/archived data.

## ODP-specific restrictions

- **ODP source objects with hierarchies** are not supported.
- **InfoCubes via ODP** not supported on SAP_BW 7.54 SP01+ (and earlier per SAP Note 2834352). Objects with a non-unique key — HANA Composite Provider (HCPR), "cube-like" ADSO, InfoCube, MultiProvider — are not supported.
- **ODP delta interval is fixed at 1 hour** and **cannot be overridden** (unlike CDS/SLT, see below).

## Connection-type guidance for ABAP sources (use SAP ABAP, not HANA)

When replicating from ECC / S/4HANA on-premise / S/4HANA Cloud / SAP BW, **use an SAP ABAP connection type**, not a HANA DB connection. For S/4HANA on-premise via Replication Flows the source connection type **must be `SAP ABAP`** — other SAP types are not supported. Reasons:

- **Security:** a direct DB connection bypasses ABAP authorization concepts and audit logs, and allows read *and* write — a potential breach.
- **Performance:** ABAP types can reuse existing DB triggers on a table; HANA type always creates its own triggers, and multiple triggers degrade source-transaction performance.
- **Cluster / INDX tables:** not supported by HANA connection type (unless converted to transparent tables).
- **Trigger lifecycle:** triggers from ABAP types are managed by the ABAP Dictionary and survive trigger-compatible table operations. HANA-type triggers are **not** Dictionary-managed and can block table changes during ABAP upgrades or cause Dictionary transports to terminate with errors. If you use HANA type as source for an `Initial and Delta` flow, **stop the flow / remove objects before an ABAP upgrade** (drops the triggers), then redeploy afterward (forces a fresh initial load).

## Consistency & data-type handling (ABAP)

- Replications from ABAP sources guarantee only **eventual consistency** on the target. For SLT cluster tables, source modifications can cause **temporarily deleted records** on the target.
- **Currency amounts:** ABAP stores currency as scaled numeric values. Correct currency-shift handling needs properly modelled **CURR ↔ CUKY** references and **TCURX** decimal definitions. The ABAP runtime has generic defaulting for a missing currency reference **only if exactly one CUKY field** exists in the structure.
- **ABAP cluster tables → HANA target with TLS:** TLS must be explicitly enabled in the HANA connection; if the server certificate is verified, the HANA server certificate **must have the SAN field set**.

## Delta load timing

- **`Initial and Delta`:** initial load runs first, then deltas are transferred every **60 minutes by default**. This `delta load interval` is configurable for **CDS** and **SLT table-based** replication — but **not for ODP** (ODP is always defaulted to 1 hour, non-overridable).
- **Delta partitions:** default is **one partition per flow** during the delta phase. Configurable for CDS views and SLT table-based replication.

## Operational recommendation

- **Stagger run times** across data flows, replication flows, and task chains. There is a limit on concurrent run starts; approaching it causes delays.

## SAP Help references

- [Editing an Existing Replication Flow](https://help.sap.com/docs/SAP_DATASPHERE/c8a54ee704e94e15926551293243fd1d/a24c71f3ba7548909534d4cb52cefbfc.html)
- [Source objects without primary keys](https://help.sap.com/docs/SAP_DATASPHERE/c8a54ee704e94e15926551293243fd1d/2267a9f6a5724ec0ae5632db4f9f70e5.html)
- [Delta partitions / delta load interval](https://help.sap.com/docs/SAP_DATASPHERE/c8a54ee704e94e15926551293243fd1d/3f5ba0c5ae3944c1b7279bb989a2a5b5.html)
- [Currency shift handling](https://help.sap.com/docs/SUPPORT_CONTENT/datasphere/6140463188.html)
