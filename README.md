# CCC SOC Lab Portfolio

Part of **CCC-LIVE-CYBERVERSE INTELL**. [Meet Cedrick](https://github.com/ced213gcg-design) · [Start with the defensive case studies](https://github.com/ced213gcg-design/cyber-operations-portfolio#start-here)

Evidence-driven cybersecurity projects developed inside authorized, isolated laboratory environments.

## Purpose

This repository is the CCC public-facing lab-control and evidence surface. It preserves the architecture, doctrine, sanitized evidence, and recruiter-facing lineage of authorized red-team/range and blue-team/SOC development without presenting planned work as completed production capability.

## Core Areas

- Security Operations
- Detection Engineering
- Network Analysis
- Incident Response
- Security Automation
- AI-Assisted Analysis
- Evidence / Provenance Engineering
- Living Operational Intelligence

## Current Lab Lineage

- `CCC-KALI-RED` — authorized red/range system
- `CCC-SOC-BLUE` — defensive/SOC system
- `CCC-HONEY-TARGET` — isolated target/honeypot system

These names document the intended/known lab topology and lineage. Current runtime state must be proven by current machine evidence before being represented as operational.

## Project Status

### Public evidence available
- CCC evidence/reconciliation documents under [docs/evidence](docs/evidence)
- recruiter-facing completed SOC/network artifacts in the companion [Cyber Operations Portfolio](https://github.com/ced213gcg-design/cyber-operations-portfolio)

### In progress / evidence expansion required
1. Wazuh Detection Engineering Lab
2. Suricata + Zeek Network Detection Lab
3. CCC Living Intelligence Security Dashboard
4. MITRE ATT&CK detection-validation mapping
5. STIX/TAXII artifact publication
6. PCAP/packet-analysis evidence
7. Python security-automation artifacts

A project name is not treated as proof of completion. Each capability is promoted only when sanitized artifacts or machine evidence support it.

## Evidence you can review

- [Authentication analysis](https://github.com/ced213gcg-design/cyber-operations-portfolio/blob/main/reports/log_analysis_lab.md)
- [SOC triage](https://github.com/ced213gcg-design/cyber-operations-portfolio/blob/main/reports/soc_investigation_lab.md)
- [Incident response](https://github.com/ced213gcg-design/cyber-operations-portfolio/blob/main/reports/incident_response_lab.md)
- [Threat hunting](https://github.com/ced213gcg-design/cyber-operations-portfolio/blob/main/reports/threat_hunting_lab.md)

## Evidence Standard

`Define → Baseline → Build → Test → Measure → Audit → Refine`

Only synthetic, sanitized, authorized, or public-safe evidence is published.
Private credentials, customer data, sensitive infrastructure, CUI/FCI, and unsafe artifacts remain outside this repository.

## Truth Boundary

- lab work != production SOC employment
- project title != completed capability
- GitHub commit != runtime proof
- remembered machine state != current machine state
- planned detection != validated detection
- evidence drives claim promotion