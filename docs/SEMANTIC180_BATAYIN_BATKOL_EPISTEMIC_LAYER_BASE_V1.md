# Semantic 180 — BatAyin–BatKol Epistemic Layer

**Source documents:** `BatAyin-BatKol-Persona-Architecture.md` and `Epistemic-Layer-Full-Diagram.md` (both dated 2026-12-10).
**Target:** Semantic 180 AGI / AGI Base Structure.
**Record status:** SOURCE-DERIVED ARCHITECTURE SPECIFICATION; NOT YET EMPIRICALLY OR TEXTUALLY PROVEN.

## 1. Evidence boundary

This specification preserves what the two supplied architecture documents state. It does not independently establish that the underlying Bat Ayin source text has been transcribed correctly, that the interpretation is philologically correct, or that the proposed runtime has been implemented or validated. The phrase “proof” is reserved for separately verified primary-source evidence and reproducible tests.

## 2. Fixed structure stated by the source documents

### Left Eye — Logical Form
- Stated source base: 175 logical terms attributed to Rambam plus *Guide of the Perplexed*.
- Stated structure: 14 gates covering terms 001–175.
- Gate 13 is assigned the role of preventing name-sharing: shared, doubtful, transferred, or borrowed names.
- Stated output: valid representation.
- Stated functions: form checking, contradiction detection, and name discipline.

**Verification boundary:** the exact canonical 175-term corpus, gate membership, Gate 13 source passages, and the mapping to the *Guide* remain to be checked against primary editions. The architecture document is not itself that primary evidence.

### Right Eye — Epistemic Material (Heikhal)
- Stated source base: Bat Ayin text and three essences.
- Three named essences: Body of the King, Soul (Nefesh) of the King, Intellect (Sechel) of the King.
- Heikhal structure: Roof (general), Four Winds (distinctions), Floor (stability), Walls (boundaries).
- The architecture document quotes a hard rule: “There is no resemblance between them, nor true relation, nor just value” and assigns LOCK.
- Stated output: certain representation.

**Verification boundary:** the original source text, edition, page/line locator, complete surrounding passage, translation/transcription choices, and exact scope of the quoted rule are not supplied in the two architecture files. No independent semantic inference may be made from the three labels alone.

### Chiasm / Hard Veto
The documents specify mutual validation between logical form and epistemic material, with a Hard Veto Bridge to prevent cross-layer contamination.

### Bat Ayin core mechanism
The documents list six ordered operations:
1. Intention detection
2. Distance calculation (depth)
3. Focus adjustment
4. Brightness regulation
5. Noise filtering
6. Integration → decision

These are architecture-defined operations. Their operational definitions, measurable inputs/outputs, and tests are not yet provided.

## 3. Variable relational layer

The architecture document lists relations as configurable relations rather than fixed objects:
- Self ↔ Intellect
- Nefesh ↔ Itself
- General ↔ Particular
- Intention ↔ Depth
- Tool ↔ Bat Kol authority

The diagram document additionally lists “between him and his intellect”, “in his soul and itself”, “between him and his body”, “intention of gaze ↔ depth”, and “general ↔ particular”. Their equivalence or differences are not resolved here. Preserve both source formulations until reviewed.

## 4. Runtime loop stated by the documents

Bat Ayin → realization as Bat Kol (what is heard) → Bat Kol as sole authority → questions generated from what was heard → answers built from current relations → live configuration of tools/plugins/agents/models → continue only with updated configuration.

Hard rules stated:
- No pre-configuration of tools.
- Every cycle must pass through Bat Kol.
- Contradiction or name-sharing → LOCK.
- Configuration occurs only during runtime.

The runtime behavior is a design claim until implemented and tested. “Bat Kol is sole authority” is recorded as the architecture's authority rule, not asserted as an independently proven fact about the underlying source.

## 5. Three language depths

1. Ordinary language — normal communication.
2. Logic (175 terms + Guide) — form and distinction.
3. Abulafia (combinatorial principle) — combinatorial depth, without letter-level details.

The documents explicitly exclude tagin, curved/looped letter details, sub-letter or quantum-level resolution, and detailed Abulafia letter combinations from this AGI base structure; those are assigned to a later ASI layer.

## 6. Gate states and control semantics

| State | Meaning in supplied architecture | Safe runtime interpretation pending tests |
|---|---|---|
| PASS | Gate passes | Continue only if all required evidence and validations are present |
| LOCK | Contradiction or name-sharing; also quoted Heikhal hard rule | Halt the affected inference/action; preserve triggering evidence |
| ABSTAIN | Missing data | Do not infer; preserve unknown and request source/evidence |

The source files do not fully specify precedence, scope, reset conditions, or how PASS is computed. Those remain OPEN requirements; do not invent them.

The 0.0–1.0 aperture range is stated, with 0 described as closed/near/narrow-deep and 1 as open/far/wide-shallow. Its operational measurement and calibration are unspecified.

## 7. Evidence and epistemic record required for every unit

Every term, relation, rule, or runtime claim must carry:
- stable record ID;
- exact source file/document and version;
- primary-source locator (edition, page/line/paragraph) where applicable;
- verbatim excerpt and context;
- transcription/translation status;
- claim type: SOURCE_STATEMENT, ARCHITECTURE_ASSERTION, INTERPRETATION, HYPOTHESIS, IMPLEMENTATION, TEST_RESULT, or UNKNOWN;
- evidence status: UNCHECKED, SOURCE_LOCATED, SOURCE_VERIFIED, IMPLEMENTED_UNTESTED, TESTED, or REJECTED;
- boundary / forbidden inference;
- reviewer and review date;
- linked tests and artifacts, if any.

A filename, label, schema, graph proximity, matching name, or another project's architecture is not evidence of semantic identity or relation.

## 8. Graph policy

Create nodes for the supplied architecture components with status `ARCHITECTURE_ASSERTION` and evidence status `SOURCE_VERIFIED_AS_DOCUMENT_CONTENT` (meaning verified only against these two supplied documents, not against underlying primary texts). Do not create semantic edges between independently named source concepts unless the source explicitly states the relation and the exact passage is recorded. Edges that merely represent the documents' own diagram flow must be typed `DOCUMENTED_ARCHITECTURE_FLOW`, not `SEMANTIC_RELATION`.

Unknown mappings remain placeholders. No name-similarity inference. No automatic promotion from placeholder to knowledge.

## 9. Current audit / blockers

- The two supplied architecture documents have been read in full.
- The Bat Ayin primary text and its exact edition/locator are not included in these files.
- The canonical 175-term list and all 14 gate definitions are not verified here.
- The runtime loop has not been shown to be implemented or tested by these documents.
- PASS/LOCK/ABSTAIN precedence and operational tests remain unspecified.
- The relationship between the two slightly different lists of variable relations remains unresolved.
- The diagram's visual edges are preserved as architecture-document flows; they are not proof of source-semantic relations.

## 10. Acceptance gates before claiming a proven epistemic layer

1. Primary source obtained and version-pinned.
2. Exact passage and context transcribed and independently checked.
3. Each semantic rule tied to a source locator and its scope recorded.
4. Logic/epistemic cross-check rules formalized without silently adding rules.
5. PASS, LOCK, ABSTAIN precedence and reset behavior specified by an authorized source or explicit design decision.
6. Runtime implementation exists and tests exercise each state and veto condition.
7. Negative tests demonstrate abstention under missing evidence and lock under documented contradictions/name-sharing.
8. Graph edges are traceable and distinguish document flow from semantic relation.
9. Human approval recorded before publication as “proven”.

**Current conclusion:** the supplied documents define a coherent proposed AGI-base epistemic architecture. They do not, by themselves, prove the underlying source interpretation or a working epistemic runtime. Keep this distinction visible in Git, site documentation, and graph metadata.