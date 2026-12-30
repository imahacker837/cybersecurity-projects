# Azure Sentinel SOC Lab (v1 — Schema & Triage Prep)

Starter SOC portfolio module documenting KQL hunting concepts, incident triage structure, and OPSEC/redaction standards for Microsoft Sentinel.

> **Status:** No live Azure Sentinel workspace or production log ingestion is connected in v1. Queries and incident notes below are schema-aligned drafts/simulations prepared for future lab validation.

## Planned Scope
- **Log Sources (Target):** `SigninLogs` (Entra ID), `Syslog` / Linux auth telemetry, `SecurityAlert`
- **Focus:** Hunting failed authentication bursts, correlating source IPs, and standardizing analyst triage notes
- **OPSEC:** Placeholder tenants, synthetic/defanged IOCs, and redacted hostnames

## Contents
- [`queries/ssh-brute-force-hunt.kql`](queries/ssh-brute-force-hunt.kql) — KQL hunting query for repeated SSH/auth failures
- [`incidents/inc-01-ssh-auth-anomaly.md`](incidents/inc-01-ssh-auth-anomaly.md) — Triage template & containment workflow
