# 3I/ATLAS (CERN) — Draft Report (2025-12-03)

Note: No public, official ATLAS/CERN definition of “3I/ATLAS” was found. This report uses a provisional framing (Intelligence, Integration, Iteration) for external readers and will be updated if an internal canonical definition is provided.

Disambiguation: This document concerns the CERN ATLAS experiment context. It is not about the astronomical object “3I/ATLAS,” which NASA describes as an interstellar comet discovered July 1, 2025 by the ATLAS survey in Chile (see NASA overview: https://science.nasa.gov/solar-system/comets/3i-atlas/). Use explicit labels: “3I/ATLAS (astronomy)” vs. “3I/ATLAS (CERN).”

## Executive Summary
- 3I/ATLAS (provisional) frames a program to make the ATLAS experiment more scientifically rigorous and operationally resilient through three pillars: Intelligence, Integration, and Iteration.
- Objectives: Improve data quality and throughput, reduce time-to-analysis, and strengthen governance and reproducibility across ATLAS’ distributed collaboration.
- Outcomes: Clear interfaces and provenance, adaptive compute/data workflows, and continuous validation at scale.

## Background: ATLAS at a Glance
- Large, long-lived high-energy physics experiment at the LHC, with distributed teams, petabyte-scale data, and heterogeneous subsystems.
- Success depends on reliable detector operations, robust reconstruction software, distributed computing (WLCG), and disciplined collaboration processes.

## What is “3I”?
Provisional definition for external audiences (pending internal confirmation): Intelligence, Integration, Iteration. If an official ATLAS definition differs, this report will be revised to align with the canonical wording and citations.

Rationale: These pillars address sensing/decision-making, interoperability across complex subsystems, and safe evolution over decades of operations.

## Pillars and Application to ATLAS
### Intelligence
- Data-driven decision support: triggers, calibration, reconstruction parameter tuning, resource allocation.
- Practices: explainable models, uncertainty reporting, human-in-the-loop controls.

### Integration
- Contracts across subsystems: versioned schemas, configuration management, identity/access, observability, provenance.
- Interoperability > uniformity: allow specialized tools with clear interfaces and shared libraries for core concerns.

### Iteration
- Change management for a long-lived experiment: RFCs, deprecation timelines, back-compat data schemas, staged rollouts/shadow modes.
- Continuous validation: golden datasets, regression suites, performance SLOs.

## Architecture Sketch
- Control plane: configuration, identity/auth, policy, and telemetry spanning detector, DAQ, and software stacks.
- Data plane: event data, metadata/provenance, derived datasets; reproducible pipelines (containers, pinned envs).
- Compute plane: grid and cloud resources; scheduling with quotas and fair-share; cost and performance dashboards.

## Governance and Process
- Decision logs and change records; roles and responsibilities for subsystem leads and software coordinators.
- Review gates: design reviews, operations readiness, and periodic audits of provenance and data quality.

## How This Applies Operationally (Examples)
- Provenance hardening with Rucio: enrich dataset metadata, enforce lineage capture, and standardize retention policies to improve reproducibility.
- Workload efficiency via PanDA: prioritize data locality and fair-share, surface SLOs and cost/performance dashboards to guide iteration.
- Staged HL‑LHC upgrades: shadow deployments of new trigger/reconstruction algorithms with rollback and deprecation timelines.

## Roadmap (Illustrative)
- Phase 0: Confirm definition and success metrics; align stakeholders.
- Phase 1: Baseline observability and provenance; document interfaces.
- Phase 2: Pilot intelligent triggers/reconstruction tuning; harden contracts.
- Phase 3: Scale pilots; codify iteration process and deprecation policies.

## Risks & Mitigations
- Ambiguity of "3I" scope → Define, cite, and communicate early; publish glossary.
- Tool proliferation → Enforce contracts and shared libraries; limit critical paths.
- Change fatigue → Stage rollouts; maintain rollback paths; communicate timelines.

## Metrics
- Time-to-analysis, reprocessing cycle times, data quality flags per run, reproducibility rate from fresh checkout, incident MTTR.

## Recommendations
- Confirm canonical 3I definition and sources with @research; update this report accordingly.
- Establish a small cross-functional working group to maintain 3I standards (contracts, provenance, validation).
- Start with a focused pilot (e.g., reconstruction parameter tuning + provenance hardening) and publish results.

## Sources (Public, authoritative)
- The ATLAS Experiment — ATLAS (2025): https://atlas.cern/discover/experiment
	- “ATLAS is a general-purpose particle physics experiment at the Large Hadron Collider (LHC) at CERN…”
- Collaboration membership — ATLAS (2025): https://atlas.cern/join
	- “The unprecedented experimental challenges faced by ATLAS require the advancement of technology in electronics, computing and data processing.”
- Rucio: Scientific Data Management — CERN (site): https://rucio.cern.ch/
	- “Our largest installation for the ATLAS Experiment is responsible for more than 1 exabyte of data… distributed over 120 data centres globally…”
- PanDA documentation — PanDA (2025): https://panda-wms.readthedocs.io/en/latest/
	- “The Production and Distributed Analysis (PanDA) is a data-driven workload management system capable of operating at massive data processing scale…”
- Worldwide LHC Computing Grid — CERN (2025): https://wlcg.web.cern.ch/
	- “Provide global computing resources to store, distribute and analyse the ~200 PB/year of LHC data.”

Note: Collaboration-internal or restricted sources may further define “3I/ATLAS”; reference them when available and update this report accordingly.

---

Appendix A: Glossary (to be filled once 3I is defined)

Appendix B: Example interface contract templates (schemas, config, provenance)

## Figures (Suggested)
- ATLAS governance map (roles → boards → activities)
- Data/compute flow: TDAQ → Rucio datasets → PanDA jobs → WLCG sites
- HL‑LHC timeline with upgrade phases and 3I milestones

---

Summary for README (optional)
- 3I/ATLAS is presented provisionally as Intelligence, Integration, Iteration to strengthen rigor, interoperability, and safe evolution across ATLAS.
- Focus areas: provenance with Rucio, workload efficiency via PanDA, and staged HL‑LHC upgrades with rollback.
- Grounded in public ATLAS/CERN computing references (ATLAS overview, Rucio, PanDA, WLCG); will update if a canonical 3I definition is provided.
