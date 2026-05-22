# ATTESTATION — hexa-sscb (docs-only · D116)

**Status**: substrate migrated · this repo is **docs-only**.

## Governance

- **D116** (demiurge constitution): per-domain sibling repos hold **docs only** — code lives in canonical stdlib home.
- **`project.tape` @D d3** (demiurge): _"algorithm / implementation code lives in the canonical stdlib home (per-language root) — topical sister folders / per-domain repos hold docs · manifests · examples only"_.

## Code home (SSOT pointer)

All hexa-sscb substrate (algorithm code · verifiers · tests · firmware) now lives at:

> **`hexa-lang/stdlib/sscb/`** (https://github.com/dancinlab/hexa-lang · `stdlib/sscb/`)

## Migration provenance (all MERGED hexa-lang PRs)

| PR | scope |
|---|---|
| dancinlab/hexa-lang#271 | `specify.py` — domain spec record producer (SSCB walkthrough Step 1) |
| dancinlab/hexa-lang#273 | `structure.py` — BOM tree (networkx DiGraph) producer (Step 2) |
| dancinlab/hexa-lang#274 | `design.py` — ngspice netlist + KiCad stub + dossier (Step 3) |
| dancinlab/hexa-lang#275 | `structure.py` restore (deletion undo) |
| dancinlab/hexa-lang#277 | `handoff.py` — cert-dossier bundle template (Step 4 · LAST · 7-verb closure) |
| dancinlab/hexa-lang#304 | verify/ · tests/ · firmware/ substrate migrated from hexa-sscb |

## Removed in this PR (byte-identical-verified vs `hexa-lang origin/main` BEFORE rm)

20 substrate files (~2,000 LOC) — every blob SHA matched the hexa-lang counterpart at `stdlib/sscb/...`:

- `verify/sscb_atlas_check.py` → `stdlib/sscb/verify/sscb_atlas_check.py`
- `verify/sscb_verify.py` → `stdlib/sscb/verify/sscb_verify.py`
- `verify/atlas_anchors.py` → `stdlib/sscb/verify/atlas_anchors.py`
- `verify/cross_doc_audit.py` → `stdlib/sscb/verify/cross_doc_audit.py`
- `verify/bom_lattice.py` → `stdlib/sscb/verify/bom_lattice.py`
- `tests/conftest.py` → `stdlib/sscb/tests/conftest.py`
- `tests/test_acceptance.py` → `stdlib/sscb/tests/test_acceptance.py`
- `module/firmware/Makefile` → `stdlib/sscb/firmware/Makefile`
- `module/firmware/README.md` → `stdlib/sscb/firmware/README.md`
- `module/firmware/.gitignore` → `stdlib/sscb/firmware/.gitignore`
- `module/firmware/linker/stm32f429zi.ld` → `stdlib/sscb/firmware/linker/stm32f429zi.ld`
- `module/firmware/include/stm32f4xx_min.h` → `stdlib/sscb/firmware/include/stm32f4xx_min.h`
- `module/firmware/include/sscb.h` → `stdlib/sscb/firmware/include/sscb.h`
- `module/firmware/include/freestanding/stdint.h` → `stdlib/sscb/firmware/include/freestanding/stdint.h`
- `module/firmware/startup/startup_stm32f429.s` → `stdlib/sscb/firmware/startup/startup_stm32f429.s`
- `module/firmware/src/fault_handler.c` → `stdlib/sscb/firmware/src/fault_handler.c`
- `module/firmware/src/system_init.c` → `stdlib/sscb/firmware/src/system_init.c`
- `module/firmware/src/gate_driver.c` → `stdlib/sscb/firmware/src/gate_driver.c`
- `module/firmware/src/adc_dma.c` → `stdlib/sscb/firmware/src/adc_dma.c`
- `module/firmware/src/main.c` → `stdlib/sscb/firmware/src/main.c`

## Kept (D116-compliant)

- **Narrative / governance**: `README*` · `CITATION.cff` · `LICENSE` · `LATTICE_POLICY.md` · `LIMIT_BREAKTHROUGH.md` · `TAPE-AUDIT.md` · `IMPORTED_FROM_CANON.md` · `IMPORTED_FROM_CANON.tape` · `AGENTS.tape` · `CLAUDE.md`
- **Docs**: `doc/` · `docs/`
- **Papers**: `papers/`
- **Domain assets / source narrative**: `sscb/` (top-level domain dir) · `core/` · `module/` remainder (firmware substrate removed; module-level non-code retained if any)
- **Pre-existing build artifacts**: `build/`

## Sibling cellrun pointer

This repo continues to participate in cellrun (`hexa cellrun sscb …`) — the dispatcher resolves `sscb` to `hexa-lang/stdlib/sscb/` (the canonical home).

## Reviewer note

This is a **DESTRUCTIVE git-rm PR**. User reviews the deletion — do NOT admin-merge.
