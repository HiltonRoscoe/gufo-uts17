# gUFO-Unicode Character Encoding Model

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uts17#`. Turtle prefix `uts17`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Unicode Technical Report #17, Unicode Character Encoding Model, revision 9, 2022-11-11. The pinned copy is `references/tr17-9.html`. There is no corrigendum. The ontology is CC BY 4.0. The pinned report stays the Unicode Consortium's document.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/model-cq.ttl` are the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import. Citation records in `ontology/references.ttl` import `https://hiltonroscoe.com/ns/gufo/citation#` and are not loaded by the reasoner.

Definitions in the Turtle are original wording. `uts17:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr17-9.html          pinned revision 9
ontology/foundational.ttl       spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl  spine examples, empty
ontology/model.ttl              domain module
ontology/model-abox.ttl         examples
ontology/alignment-charmod.ttl  markup:alignsWith only
ontology/references.ttl         citation record, not reasoned
ontology/clauses.ttl            leaf manifest
ontology/coverage.ttl           one Coverage- entry per leaf
ontology/extracted-manifest.txt re-extraction of references/
ontology/provisions.tsv         requirement rows from that extraction
cq/                             competency-question catalogs the gate executes
docs/clause-map.md              clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The spine declares no domain class. Do not fill it with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, the reference row is in the spine comment and in `docs/clause-map.md`. This specification does not import UAX #9, UAX #29, or the Character Model. Do not add classes to another specification's namespace.

A normative production is encoded, or recorded with a rationale that names an expressivity limit. This report states no RFC 2119 requirement.
