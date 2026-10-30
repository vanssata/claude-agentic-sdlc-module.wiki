# Workflows and Risk Tiers (retired in 3.0)

> **The risk tiers T0–T6 were removed in RiskRails 3.0.** A change is now weighed on six axes and runs in one of three modes — light, guarded, full.

- The modes, the axes and how they are measured: **[[Weight and Modes]]**
- The five workflows (feature, bugfix, refactoring, hotfix, investigation): **[[Workflows]]**
- Moving a 2.x project over (migration `0007_weight_model` carries your risk-tier edits into `weight.json`): **[[Upgrading to 3.0]]**

For report continuity the journal still carries a `tier_set` label for one version: light → T2, guarded → T4, full → T5, full_irreversible → T6. It never decides a gate.
