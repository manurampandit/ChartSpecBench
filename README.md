# ChartSpecBench
Introduce ChartSpecBench  and Structural Rescue  implementation

This repo will introduce the initial framework and artifacts for ChartSpecBench, a new 5-pillar benchmark for NL-to-Visualization (NL-to-VIZ), along with the Intermediate Configuration (IC) spec layer for structural validity.

**Key Features:**
- ChartSpecBench : A 1,216-case benchmark designed to move beyond single-number leaderboards.1
- 5-Pillar Protocol: Evaluates systems on Aggregate (P1), Probes (P2), Ranking Stability (P3), Contamination Stratification (P4), and Causal Ablation (P5).1
- Component-Decomposed Scoring: Replaces a single composite score with a weighted average of seven components (e.g., chart_type, encodings, filters) to diagnose the location of system failures.1
- Structural Rescue : Implements an IC spec layer between the LLM and the final ChartSpec. This decomposition enables a deterministic applier to handle structural invariants and defaults (structural rescue).1
- Performance Insight: The IC layer yields a measured +5.35 pp composite lift for GPT-4o on 748 generate-flow cases, primarily by rescuing structurally-incomplete chart types (e.g., pie, geo, point).1

**Release Plan:**
- The framework, the 500-case curated subset (with DATASHEET), and a submission leaderboard are planned for open-source release by end-of-July 2026. Timeline revised due to review process. 
- Supplemental materials, including the complete protocol (S6) and forensic reports (S1), will be released alongside the paper.
