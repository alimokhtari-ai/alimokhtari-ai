# Selected case studies

These are public engineering projects and reference demos, not claims of client engagements.

## Agent Eval Lab: inspect an agent's behavior, not just its answer

**Problem.** A support agent can sound helpful while taking a forbidden action or skipping escalation.

**Approach.** A provider-neutral Python adapter contract normalizes results into tool trajectories, structured output, timing and telemetry. Deterministic graders enforce permissions, output contracts, retries and regression policies. A reference support agent exercises approval-before-refund and fault recovery against synthetic data.

**Evidence.** At the 2026-12-27 review, Python 3.12 independently ran 37 unit tests, 44/44 core mock tasks and 75/75 reference support tasks. Both suites passed against the fetched public main snapshot. The results are deterministic framework/integration evidence only; no hosted-model evaluation was run.

**Limits.** Thin provider adapters do not execute a full external tool loop. Redaction and trace import need further hardening. No real customer or production benchmark claims.

[Repository](https://github.com/alimokhtari-ai/agent-eval-lab) · [Implementation case study](https://github.com/alimokhtari-ai/agent-eval-lab/blob/main/docs/CASE_STUDY_SUPPORT_OPS.md) · [Release](https://github.com/alimokhtari-ai/agent-eval-lab/releases/tag/v0.3.0)

## RAVAL: separate uncertain extraction from exact calculations

**Problem.** A vehicle quote must use the right row, assumptions and payment schedule. An invented number is not acceptable.

**Approach.** A six-stage Python workflow separates extraction, validated CSV lookup, Decimal arithmetic, response assembly and output validation. It records source version and request identity. Fixture mode runs without credentials; optional external model and Telegram adapters are separate.

**Evidence.** 80 Python tests independently passed on 2026-12-27. The repository records 15 browser scenarios; those were not rerun in this audit. Its sample CSV and financial assumptions are educational, not a commercial lending offer.

**Limits.** No live provider/Telegram call has been demonstrated here. Local server and sample data do not establish deployment or real automotive clients.

[Source and setup](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/raval) · [Verification](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/blob/main/raval/docs/VERIFICATION-fa.md)

## DAKHL: useful software without unnecessary infrastructure

**Problem.** A Persian-speaking user needs a simple way to track money in tomans by Jalali month, without a separate hosted account.

**Approach.** A standalone HTML app stores the ledger locally, validates integer amounts and backups, and defines clear category-limit boundaries. A reproducible build embeds application assets.

**Evidence.** 15 core tests independently passed on 2026-12-27; the repository additionally records 18 browser and 3 regression scenarios. Those browser tests were not rerun in this audit.

**Limits.** This is a local personal-finance tool, not an AI model or a production accounting system. No device/Safari or Excel interoperability certification.

[Demo](https://alimokhtari-ai.github.io/dakhl/) · [Source and verification](https://github.com/alimokhtari-ai/alimokhtari-ai.github.io/tree/main/dakhl)

## Reusable interface-language skills

Human Simple Frontstage (Persian) and Plain Language Product Copy (English) turn dense technical language into usable product copy, preserving consent, truth and user choice. Their workflows validate packaging and skill structure, not independently measured human comprehension. Further human evaluation would strengthen the claim.

[Persian skill](https://github.com/alimokhtari-ai/human-simple-frontstage) · [English skill](https://github.com/alimokhtari-ai/plain-language-product-copy)
