---
term: "draft-moore-scitt-ciris-trace"
category: protocol
earliest_known_public_use: "2026-11-20"
earliest_source_url: "https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-trace/"
scope_claimed: "the CIRIS agent reasoning trace and its context manifest as specified to the IETF: a signed, six-part record of one agent decision and the provenance of the prompt context it was made in"
---

# IETF Internet-Drafts: Signed Reasoning Traces of CIRIS Agents, and Context Manifests

Two companion drafts to [draft-moore-scitt-ciris-ceg](ietf-ceg.md):

- **`draft-moore-scitt-ciris-trace`**, *Signed Reasoning Traces of CIRIS Agents*: the complete trace of one agent decision, signed, and how it is carried in CEG.
- **`draft-moore-scitt-ciris-trace-context`**, *Context Manifests for the CIRIS Agent Trace: Prompt Context Provenance for AI Agent Decision Traces*: a record of what was in the prompt context when the decision was made.

The trace itself is older than the drafts: the agent has emitted six-part signed traces since 2025-12-30 ([`CIRISAgent@327f00167`](https://github.com/CIRISAI/CIRISAgent/commit/327f00167), *"6-component trace capture for Coherence Ratchet"*).

## Earliest known public use

- **2026-11-20**: both drafts posted as `-00` on the IETF Datatracker ([trace](https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-trace/), [trace-context](https://datatracker.ietf.org/doc/draft-moore-scitt-ciris-trace-context/)). They were committed in CIRISConstitution on 2026-11-19 ([`d4d97eb8`](https://github.com/CIRISAI/CIRISConstitution/commit/d4d97eb8), [`1b975c35`](https://github.com/CIRISAI/CIRISConstitution/commit/1b975c35)).

## Scope of priority claim

Signed logs, JCS, Ed25519, COSE and SCITT are prior art and IETF work. CIRIS claims the trace format and the context manifest as specified. Both are individual submissions, not IETF standards or working-group documents.
