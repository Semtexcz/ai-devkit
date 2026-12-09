# 0003 — Independent engineering capabilities and autonomous delivery integration

- **Status:** Accepted as strategic direction by the maintainer; implementation
  is not authorized by this decision.
- **Date:** 2026-12-09

## Context

The [v0.1 decision](0001-minimal-devkit.md) established a configuration-first
foundation, including a Python script overlay and engineering rules. It did not
settle the long-term ownership of reusable engineering knowledge.

The [Python Kit responsibility audit](https://github.com/Semtexcz/ai-python-kit/blob/e589afccd401abf399e196d1437f511e341d752c/docs/m2.5a-report.md)
identified language-independent knowledge in Python Kit and recommended placing
it inside Dev Kit. That proposal reduces repository count, but the maintainer
prefers independent ownership: general engineering knowledge evolves separately
from autonomous delivery infrastructure.

## Decision

Adopt the independent-repository alternative (option C of the audit), not the
Dev Kit reference alternative (option B).

Dev Kit's product is the configured, integrated autonomous delivery system. It
can bundle independently maintained capabilities at compatible revisions, including
the planned `ai-software-engineering-kit`, without becoming their editable
knowledge source. It integrates an evaluated existing orchestrator, potentially
Cezar or another suitable tool, rather than implementing an orchestration
runtime. The [vision](../../vision.md#ecosystem-architecture) is authoritative for
the resulting responsibility boundaries and the [roadmap](../../plans/roadmap.md)
records the provisional execution sequence.

Apply Reuse → Configure → Extend → Build to both tools and knowledge. Prefer
existing standards and Agent Skills, review their provenance and licensing,
and create only the missing integration, policy or guidance. Use simple versioned
references or reviewed local copies when required for offline operation. No
central policy engine, shared runtime or custom kit manager is implied.

## Consequences

- General engineering guidance can evolve and be used independently of Dev Kit,
  its orchestrator and particular language ecosystems.
- Language kits retain their technical policies, tools and deterministic gates.
  Dev Kit owns composition and end-to-end delivery integration, not duplicate gates.
- Independent repositories add version and compatibility coordination. Pinned
  adoption, explicit ownership, tested composition and reversible updates are
  preferable to uncontrolled duplication.
- The existing v0.1 script overlay and release evidence remain unchanged. Its
  overlap with language-kit ownership must be resolved through an approved
  migration before direct composition is claimed.
- The orchestrator is not selected, installed or configured by this decision.
  Reproducible integration and operation are future acceptance requirements.
- This decision supersedes only the long-term knowledge-ownership interpretation
  of ADR 0001. It does not change current behavioral requirements, create a
  repository, authorize another milestone or publish a release.
