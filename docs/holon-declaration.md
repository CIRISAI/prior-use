---
term: "Holon declaration"
category: protocol
earliest_known_public_use: "2026-11-23"
earliest_source_repo: "CIRISAI/CIRISHolon"
earliest_source_commit: "cb68e848"
earliest_source_url: "https://github.com/CIRISAI/CIRISHolon/commit/cb68e848"
scope_claimed: "the names 'holon declaration', 'ciris/holon-decl' and 'holon:claim', and the format: one declaration per certified view, closed vocabularies, and a compiler that answers admitted, waiting or refused with named reasons"
---

# The Holon declaration, `holon:claim` and draft-moore-ciris-holon-decl

The **Holon declaration** is a format for stating one certified view of a multi-scale model, in the sense of [CIRISHolon](holon.md):

- one JSON declaration per holon, over closed vocabularies;
- a compiler, `holonc`, that answers **admitted**, **waiting** or **refused**, with the set of named reasons;
- a claim family, **`holon:claim`**, by which a signer states under the [CIRIS Constitution](constitution.md) that a declaration's checks held.

The format identifier is `ciris/holon-decl/0`. It is version 0 of a draft and is **not frozen**.

## Earliest known public use

- **2026-11-23**: [`CIRISHolon@cb68e848`](https://github.com/CIRISAI/CIRISHolon/commit/cb68e848), *"standard: the holon declaration, version 0 of a draft (NOT FROZEN)"*: the format, the compiler and 15 declared holons.
- **2026-11-23**: [`CIRISConstitution@d238597e`](https://github.com/CIRISAI/CIRISConstitution/commit/d238597e), *"holon:claim is a registered family: a signer's claim that a holon declaration's checks held"*.

## Subsequent significant uses

- 2026-12-02: the Internet-Draft source *The Holon Declaration: Declaring Certified Views Between Levels of a Multi-Scale Model*, `draft-moore-ciris-holon-decl-00`, committed at [`CIRISHolon@acb2d8d8`](https://github.com/CIRISAI/CIRISHolon/commit/acb2d8d8). As of 2026-12-03 it has **not been posted** to the IETF Datatracker.

## Scope of priority claim

Schema-validated declarations, closed vocabularies and compilers that refuse with reasons are standard. CIRIS claims the names and the specific format: a declaration of a certified view between levels of a model, checked by a compiler with named refusals, and attested by a registered claim family. Nothing here is an IETF standard.
