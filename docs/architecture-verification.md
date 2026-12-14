# Architecture verification: the Health-DCAT-AP-plus merge layer

Context: [nfdi-de/dcat-ap-plus Discussion #109](https://github.com/nfdi-de/dcat-ap-plus/discussions/109),
where the `dcat-ap-plus` maintainers (Hendrik Borgelt, Philip Strömert) confirmed
the intended architecture — this repo imports the LinkML port of HealthDCAT-AP's
SHACL plus `dcat-ap-plus` itself, as one clean intermediate layer. A *separate*
downstream repo specializes it further (roles, `ResearchStudy`-shaped classes,
...) — that specialization work does not belong here.

This document has two parts. The first documents *how the port itself works*
— what it reads, what it deliberately doesn't, what's been found and fixed
along the way. The second tracks the specific points we want 100% confidence
on in the *merged result*, one at a time: what's checked, how, and the
result. Each section states a claim, the check that was run to confirm or
refute it, and the actual output — not just an assertion.

## Import hierarchy (per Hendrik Borgelt's comment, Discussion #109)

Hendrik pointed at `dcat-ap-plus`'s own [extension rules](https://nfdi-de.github.io/dcat-ap-plus/latest/how-to-extend/)
as the requirement for "a correct import hierarchy." Checked directly, not
assumed — five concrete rules, each checked against what this repo actually
does:

| Rule (their docs, verbatim) | This repo |
| --- | --- |
| "Import the full DCAT-AP+ schema in your LinkML schema's `imports` section" | `health_dcat_ap_plus.yaml` imports `dcatap_plus:v0.1.0rc5/schema/dcat_ap_plus` (the w3id permalink, pinned to a release since 2026-10-19 rather than `latest`; full schema) — not a cherry-picked subset. (The label was `dcatapplus` until dcat-ap-plus v0.1.0rc5 renamed its own prefix — see the eleventh finding below.) |
| Extend classes via `is_a` | Every ported class (`HealthDataset`, `HealthAgent`, `HealthCatalogue`, ...) is `is_a: <base class>` — the core mechanism of the whole port script, not an afterthought. |
| "Create sub-slots using `is_a` on slots for stricter constraints" | Not yet used — see open item below. |
| Never modify `class_uri`/`slot_uri` on imported elements | Confirmed by construction: every `slot_usage` override in the port script only ever sets `range`/`required`/`multivalued`/`values_from` — never `slot_uri`. `class_uri` on a `Health<X>` class is always the *same* URI as its base, never a modification of the base's own definition (checked in §1 Check a — one shared SHACL shape, not two). |
| Avoid broadening cardinality on inherited properties | Every tightening found goes one direction: optional→required, or narrower `range`. Never loosens an inherited `required: true` back to `false` (confirmed elsewhere this session to be a real LinkML limitation even if attempted — a subclass's `slot_usage` can't suppress an ancestor's own required-field check). |
| Never add domain-specific classes directly to `dcat-ap-plus` itself | `repos/dcat-ap-plus` is a read-only clone (gitignored), never edited — every health-specific class lives in this repo's own `healthdcat_ap_non_public.yaml`. |

**Open item, not yet acted on:** the "sub-slots via `is_a` on slots" rule has
no example in this port yet — worth watching for once the specialization
repo starts adding roles/relations of its own, since none of the tightening
done so far needed a new slot that specializes an *existing* slot via `is_a`
(as opposed to a genuinely new top-level slot, which the port does use, e.g.
`health_category`).

## Porting HealthDCAT-AP's SHACL to LinkML

`scripts/port_healthdcat_ap_shacl_to_linkml.py` — same method NFDI4Chem used
to port plain DCAT-AP's SHACL to LinkML when building `chem-dcat-ap`: walk
every `sh:NodeShape`, turn one with a `sh:targetClass` into a LinkML class,
turn its `sh:property` shapes into slots. See the script's own docstring for
the full three-bucket mechanism (profile subclass of an existing `dcat-ap-plus`
class / genuinely new class / cardinality-tightening on an inherited slot).
This section covers what it reads, what it doesn't, and what building it for
real (not just trusting the mechanism) has turned up.

**What's parsed, per tier:** `<tier>-shapes.ttl` (mandatory constraints),
`<tier>-shapes_recommended.ttl` (recommended, non-mandatory), `range.ttl`
(class-range constraints, shared across tiers). Plus, as of this session,
`mdr-vocabularies.shape.ttl` (see "Controlled-vocabulary bindings" below).

**What's deliberately not parsed, and why that's actually fine — checked, not
assumed:**
- `imports.ttl` / `mdr_imports.ttl` — read directly: pure `owl:imports`
  manifests, lists of external ontology/vocabulary URLs (`prov-o.ttl`,
  `dqv.ttl`, the EU health-category codelist endpoint, ...). Zero
  `sh:NodeShape`/`sh:property` content — there is nothing structural in them
  to miss.
- `deprecateduris.ttl` — a deprecated→current URI mapping table, not shape
  content.

**Known issues found while building this, not visible from schema
introspection alone — this is why building real instances and generated
artifacts matters, not just trusting the mechanical walk:**

1. **Fixed — zero-slot stub classes.** Four classes HealthDCAT-AP's shapes
   reference as ranges (`Purpose`, `LegalBasis`, `PersonalData`,
   `QualityCertificate` — via `has_purpose`/`has_legal_basis`/
   `has_personal_data`/`has_quality_annotation` on `HealthDataset`) have no
   `sh:NodeShape` of their own *anywhere* in HealthDCAT-AP's release —
   confirmed by grepping every file, tier shapes and `mdr-vocabularies.shape.ttl`
   both, for zero matches. Root cause, confirmed by asking rather than
   assuming: these genuinely are pointers into external ontologies (DPV —
   Data Privacy Vocabulary, DQV — Data Quality Vocabulary) that HealthDCAT-AP
   references (`sh:class dpv:Purpose`) but never embeds a shape for. The port
   correctly stubbed them as classes, but with *zero slots* — and a
   zero-slot class can only ever be instantiated as `{}`, which
   `linkml_runtime`'s own YAML loader unconditionally rejects ("Empty list
   elements are not allowed" — `linkml_runtime/utils/yamlutils.py`,
   `seq_constructor`). Since all four are `required: true` on `HealthDataset`,
   this meant **`HealthDataset` was structurally unloadable via
   `linkml-convert` no matter what data you provided.** Fixed by giving each
   stub an `id` slot — the correct fix, not a workaround: real usage is a
   reference to an external controlled-vocabulary term (e.g. a DPV `Purpose`
   URI), so `id` is what they actually need. Side benefit: with exactly one
   slot (the identifier), LinkML treats references to them as bare identifier
   strings rather than nested objects.

2. **Fixed — `contact_point`'s range was never actually disconnected from
   `HealthKind`; the port script's per-property walk just couldn't see the
   connection.** `Kind` (`vcard:Kind`, `Dataset.contact_point`'s range) is a
   zero-slot stub in `dcat-ap-plus` itself, confirmed by reading its schema
   directly. HealthDCAT-AP's own shapes tighten `contact_point`'s
   *cardinality* only (`sh:minCount 1`, no `sh:class`/`sh:node`) — but
   *separately* define `:Kind_Shape` (`sh:targetClass vcard:Kind`, requiring
   `vcard:hasURL`/`vcard:hasEmail`), which the port already turns into
   `HealthKind`. First write of this document claimed these two were
   unconnected in the source and that narrowing `contact_point` to
   `HealthKind` locally "would mean inventing a connection" — **that was
   wrong**, caught when a user asked why a plain DCAT-AP property/class pair
   was being blamed on `dcat-ap-plus` at all. In real SHACL semantics, a
   `sh:targetClass`-scoped shape applies to *every* node of that type,
   regardless of which property pointed to it — no explicit `sh:node`
   chaining required. The connection genuinely exists in the source; the
   port script's range resolution just only ever looked at `sh:class`/
   `sh:node` on a property's *own* shape, never at whether some other,
   independently-walked shape already targets that property's declared base
   range. Fixed in `build_linkml`: when a fact has no explicit range
   narrowing but the inherited slot's own base range is itself a class that
   got profiled elsewhere in the same run, recover that as the range — not
   an invention, a restatement of what `sh:targetClass` already implies.
   `HealthDataset.contact_point` now correctly resolves to `HealthKind`, and
   converts to real RDF end to end (confirmed via `linkml-convert`, not just
   schema introspection).

   Same fix also surfaced and corrected an unrelated, latent bug in the base
   comparison logic: `base_slot()` compared a fact against
   `induced_slot(name)` with **no class context**, silently falling back to
   a slot's generic top-level definition (often just `range: string`, the
   schema default) for any slot — like `contact_point`, like `had_role` —
   whose real range is only ever set via per-class `slot_usage` in
   `dcat-ap-plus` itself. Fixed by passing the class name through; verified
   by diffing the full regenerated output line by line rather than trusting
   the change was safe, since it also correctly dropped several now-redundant
   `multivalued: true` restatements elsewhere (confirmed still correct by
   full regeneration, `pytest`, and a real instance test, not assumed safe).

3. **Found, and fixed at the port-repo level — a separate, pre-existing
   LinkML code-gen limitation (same class as the `metadata_contributor`
   quirk already documented in `HealthStudy-DCAT-AP`'s modeling guide).**
   `Dataset.frequency` is single-valued at the base; HealthDCAT-AP tightens
   it to `multivalued: true` on `HealthDataset`, correctly expressed in
   `slot_usage`. But the generated `HealthDataset.__post_init__` correctly
   wraps the value into a list, then unconditionally calls
   `super().__post_init__()` — `Dataset`'s own single-valued construction
   logic — which re-processes the now-list value with
   `Frequency(**as_dict(self.frequency))`, crashing (`TypeError: argument
   after ** must be a mapping, not list`). Not a schema authoring mistake
   (the `slot_usage` is correct and necessary) — a genuine gap in how
   LinkML generates `__post_init__` for a slot whose range or
   multivalued-ness a subclass narrows in either direction, worth raising
   upstream with LinkML itself eventually. Confirmed not limited to this
   one field either: the exact same crash reproduces on
   `HealthDistribution.format` (a different class, different base,
   confirmed independently) — this was always going to recur for every
   `Health<X>` field the vocab-range fix (§6) touched, not just
   `HealthDataset`'s.

   **Now fixed for real, not just worked around in tests.**
   `scripts/patch_post_init_shielding.py` runs as a permanent step of both
   `just gen-python` and `just gen-project` (right after the dataclasses
   are generated, before anything else uses them) — see the script's own
   docstring for the full mechanism. In short: it derives, straight from
   the schema (not a hand-maintained list), every class that narrows a
   slot in a way the parent's own generated coercion can't safely
   re-process, and rewrites that one `super().__post_init__(**kwargs)`
   line into a block that saves the already-correct values, blanks them so
   the parent's re-processing is a no-op, calls the parent, then restores
   them. Deliberately not a global, import-time monkeypatch (considered
   and rejected — see the session's own discussion): it only ever touches
   each affected class's own generated method body, so constructing a
   plain, un-profiled `dcat-ap-plus` class elsewhere in the same process is
   completely unaffected. Confirmed the fix is real, not just papering
   over the test: `tests/test_shacl_validation.py`'s own fixture-building
   helper no longer needs *any* construction workaround for these fields —
   `HealthDataset(**data)` now just works, exactly as a downstream
   consumer would call it. The schema-derived scan also caught the same
   pattern purely inside `dcat-ap-plus`'s own class hierarchy
   (`Concept`, `ConceptScheme`, `PeriodOfTime`), unrelated to anything
   this repo's port does — fixed for free by not hand-limiting the scan to
   `Health<X>` classes.

4. **Found and fixed — a real inconsistency within HealthDCAT-AP's own
   release.** `range.ttl` and `mdr-vocabularies.shape.ttl` declare
   `@prefix dcatap: <http://data.europa.eu/r5r>` — missing the trailing
   slash that `<tier>-shapes.ttl`/`<tier>-shapes_recommended.ttl` *and*
   `dcat-ap-plus`'s own schema (`dcatap: http://data.europa.eu/r5r/`) both
   have. Confirmed by reading all four files' own `@prefix` lines directly,
   not assumed. Per the Turtle spec this makes every `dcatap:X` term in
   those two files expand to a malformed, concatenated URI (e.g.
   `dcatap:availability` → `.../r5ravailability` instead of
   `.../r5r/availability`), silently failing to match any real `dcat-ap-plus`
   slot — caught because `HealthDistribution` ended up with a nonsense
   `r5ravailability` slot instead of the real `availability` one. Corrected
   before parsing (`parse_turtle_with_known_fixes` in the port script) since
   the right namespace is unambiguous (3 of 4 sources agree) — worth
   reporting upstream, but not a judgment call worth leaving broken locally.

5. **Fixed — controlled-vocabulary bindings from `mdr-vocabularies.shape.ttl`
   are now captured.** This file (35 `NodeShape`s, all named
   `*Restriction`/`*ShapeCV`) doesn't add classes or properties — confirmed:
   none of the four stub classes above or their predicates appear in it
   either — it adds *value-set* metadata to properties already ported:
   "`dct:language`'s value must be `skos:inScheme <the EU language NAL>`,"
   etc. Recorded via LinkML's own `values_from` slot metaslot (a value-set
   *reference*, explicitly not an expanded enum — see its docstring in the
   LinkML metamodel), not by fetching and inlining the actual external
   vocabularies, which would be a separate, much larger undertaking. Example,
   from the real generated output:

   ```yaml
   HealthDataset:
     slot_usage:
       theme:
         values_from:
           - http://publications.europa.eu/resource/authority/data-theme
       health_theme:
         values_from:
           - https://hdeu-dcat.acceptance.data.health.europa.eu/resource/authority/health-theme
   ```

   21 bindings resolved and applied (across `HealthDataset`, `HealthDistribution`,
   `HealthCatalogue`, and two classes the tier shapes never touched directly
   but this file does — `HealthDataService`, `HealthLicenseDocument`, created
   the same way any other touched class is). 8 correctly *not* representable
   this way, reported rather than silently dropped — spot-checked several
   rather than assumed all fine: `dct:publisher`'s restriction points at
   *another* `*_ShapeCV` (`HealthPublisherAgent_ShapeCV`), i.e. "conform to
   this whole shape," not "come from this vocabulary" — a different,
   recursive kind of constraint `values_from` can't represent; `dcat:theme`'s
   second entry and `dcat:themeTaxonomy` are bare `sh:hasValue` business
   rules ("must include theme HEAL"), not vocabulary membership; IANA
   media-type restrictions (`dcat:mediaType`/`compressFormat`/`packageFormat`)
   use `sh:pattern` (a regex), a different SHACL constraint type entirely —
   confirmed by reading `IANARestriction`'s own shape, not assumed.

**Coverage status:** `non-public` tier done. `public`/`restricted` not yet
ported — same file pattern (`--tier public`/`--tier restricted`), should
carry over directly per the script's own design.

**Evaluated, not adopted: [mleist/shacl-linkml-tools](https://github.com/mleist/shacl-linkml-tools).**
A general-purpose, bidirectional SHACL↔LinkML converter with a round-trip
isomorphism test and real CI — and genuinely broader SHACL coverage than our
script (`sh:in`, `sh:pattern`, value bounds, `sh:sparql`, `sh:or`/`sh:and`
preserved as annotations). Not a replacement, though: it's a standalone
one-file-in/one-file-out converter with no concept of merging against an
already-imported base schema — no notion of "this class already exists in
`dcat-ap-plus`, specialize it as `Health<X>` with the same `class_uri`,"
which is the actual hard, valuable part of this port. It also doesn't
mention `sh:extends` (the non-standard term `HealthAgent`'s shape uses) at
all. Worth reading `shacl_reader.py` later for `sh:pattern`/`sh:in` handling
ideas (we currently skip both — see the IANA case above) — not worth
swapping in.

## 1. Merge resolution: does `Dataset` really get the health attributes, and do `AgenticEntity`/`Activity` stay untouched?

**Claim:** `HealthDataset` (the port's specialization of `Dataset`) carries the
complete union of both schemas' properties — nothing from `dcat-ap-plus` is
lost by specializing, and nothing outside `Dataset`/`Catalogue`/`Agent`/
`Distribution`/`DatasetSeries`/`Kind` (the classes HealthDCAT-AP's SHACL
actually constrains) is touched by the port at all.

**Check a. — is the merge complete?** `SchemaView.class_induced_slots`
(LinkML's own authoritative resolver for "every slot a class has, own +
inherited") on both classes:

```
Dataset (dcat-ap-plus):  39 own+inherited slots
HealthDataset:           62 own+inherited slots
Missing from HealthDataset: NONE
```

Confirmed at two more levels, not just the schema: the generated Python
dataclass has all 62 as constructor fields (`title`, `publisher`,
`contact_point`, ... sitting alongside `health_category`, `hdab`,
`custodian`, ...); and the generated SHACL emits **one single** `NodeShape`
for `dcat:Dataset` with 49 `sh:property` entries — because `HealthDataset`
shares the exact same `class_uri: dcat:Dataset` as the base class, there is
no separate "HealthDataset shape" a consumer could apply while missing the
other. This is deliberate, not an accident of the port: it mirrors how
`chem-dcat-ap` itself specializes `Dataset` (e.g.
`SubstanceSampleCharacterizationDataset is_a Dataset, class_uri: dcat:Dataset`
— confirmed by reading its schema directly), and it matches HealthDCAT-AP's
own real design, which constrains `dcat:Dataset` directly rather than
declaring a new RDF type.

**Check b. — is anything outside the ported classes touched?**

```bash
grep -n "AgenticEntity\|DataGeneratingActivity\|^  Activity:" \
  src/health_dcat_ap_plus/schema/healthdcat_ap_non_public.yaml
# -> no matches
```

The generated HealthDCAT-AP layer (`healthdcat_ap_non_public.yaml`) never
mentions `AgenticEntity`, `Activity`, or `DataGeneratingActivity` — they
aren't reachable from HealthDCAT-AP's SHACL shapes at all (it constrains
dataset/catalog/agent-level classes, not the Activity/provenance side), so
the port script never had a reason to touch them. Confirmed directly via
`SchemaView.get_class(...).from_schema`, which reports both classes as
originating from `https://w3id.org/nfdi-de/dcat-ap-plus/` — the real,
unmodified upstream schema, not a local shadow/override.

**Result: confirmed.** The merge is additive and complete on the `Dataset`
side, and a strict no-op on the `AgenticEntity`/`Activity` side. This is the
foundation the rest of this document's checks build on.

**Check c. — real instances, not just schema introspection.** Checks a-b
above are schema-level (`class_induced_slots`, `from_schema`) — real enough,
but not proof that a real instance actually exercises the provenance
triangle DCAT-AP+ built for exactly this purpose: `Dataset.was_generated_by`
(`prov:wasGeneratedBy`, → `DataGeneratingActivity`), `Dataset.is_about_entity`
(`dcterms:subject`, → `EvaluatedEntity`), `Dataset.is_about_activity`
(`dcterms:subject`, same predicate, → `EvaluatedActivity`). Built a real
instance with all three populated and pushed it through `linkml-validate`
and `linkml-convert` end to end (the two bugs this surfaced — the stub-class
and `dcatap:` prefix issues — are documented in the Porting section above,
where they belong; this section keeps just the result). Result:

```turtle
<https://example.org/dataset/cancer-registry-2024> a dcat:Dataset ;
    dcterms:subject <https://example.org/activity/diagnostic-reporting-process>,
        <https://example.org/population/regional-cancer-patients-2024> ;
    prov:wasGeneratedBy <https://example.org/activity/cancer-registry-collection-2024> .

<https://example.org/activity/cancer-registry-collection-2024> a prov:Activity ; ...
<https://example.org/activity/diagnostic-reporting-process> a prov:Activity ; ...
<https://example.org/population/regional-cancer-patients-2024> a prov:Entity ; ...
```

Confirmed on `HealthDataset` specifically for validation (a full, entirely
schema-valid `HealthDataset` instance carrying all three properties passes
`linkml-validate` cleanly — proving the merge doesn't just leave these slots
present but structurally usable together with the health-specific ones).
The RDF conversion above is shown on plain `Dataset`; a full `HealthDataset`
instance was also built and converts correctly for every field including
`contact_point` (once genuinely blocked here, now fixed — §Porting #2) —
it's not shown in full because one unrelated field, `frequency`, still hits
the separate LinkML code-gen limitation documented at §Porting #3. Neither
blocker touches `was_generated_by`/`is_about_entity`/`is_about_activity`
themselves, which Check a already proved are inherited by `HealthDataset`
completely unchanged, so the `Dataset`-level result above is equivalent
evidence for `HealthDataset` too.

Minor, unrelated finding while building the test data: `EvaluatedEntity.title`
is single-valued while `EvaluatedActivity.title` (and `Dataset.title`,
`DataGeneratingActivity.title`) are multivalued — an inconsistency worth
knowing when authoring instances, not necessarily a bug worth raising.

## 2. `AgenticEntity` vs `Agent` — confidence in the intended usage

**Claim (per the maintainers, Discussion #109):** `Agent` (`foaf:Agent`) is
for "who published/created this dataset" (Entity-scoped, DCAT-AP proper);
`AgenticEntity` (`prov:Agent`) is for "who was associated with the
*activity* that produced it" (Activity-scoped, DCAT-AP+'s own PROV-O layer)
— deliberately kept as two separate hierarchies rather than merged, to stay
faithful to the PROV-O pattern rather than overloading `Agent`.

**Check — is this structurally real, not just documentation?**

```
Dataset.publisher:  range=Agent          slot_uri=dcterms:publisher
Dataset.creator:    range=Agent          slot_uri=dcterms:creator
DataGeneratingActivity.carried_out_by: range=AgenticEntity  slot_uri=prov:wasAssociatedWith

Agent:          class_uri=foaf:Agent, is_a=None, mixins=[]
AgenticEntity:  class_uri=prov:Agent,  is_a=None, mixins=[ClassifierMixin]

Agent ancestors:         [Agent]                       -- fully independent
AgenticEntity ancestors: [AgenticEntity, ClassifierMixin]  -- no relation to Agent
```

`class_ancestors` confirms there is no `is_a`/mixin relationship between the
two at all — genuinely two separate hierarchies, exactly as described.

**Check — does the HealthDCAT-AP port respect this, or blur it?** The port
introduced two agent-like classes (`hdab`/`custodian`/`publisher` are all
Entity-scoped concepts — "who published/is responsible for this dataset,"
not an Activity role):

```
HealthAgent:          is_a=Agent  (ancestors: [HealthAgent, Agent])
HealthPublisherAgent: is_a=Agent  (ancestors: [HealthPublisherAgent, Agent])
```

Both correctly specialize `Agent`, not `AgenticEntity` — consistent with
their real semantics.

**Result: confirmed**, both for the base schema and for the port.

## 3. `id` and `other_identifier` on `AgenticEntity` — ORCID/ROR/IdRef readiness

**Claim:** `AgenticEntity` has a required `id` (a real URI — an ORCID/ROR IRI
can be used directly as the subject) plus an optional, multivalued
`other_identifier` (range `Identifier`: `title` + `notation`) for a second
scheme when an agent has more than one — e.g. ORCID as `id`, IdRef as
`other_identifier`.

**Check — schema-level.**

```
AgenticEntity.id:               range=uriorcurie  required=True
AgenticEntity.other_identifier: range=Identifier   multivalued=True  slot_uri=adms:identifier
Identifier class: slots=[notation, title, description], class_uri=adms:Identifier
```

Cross-checked against `dcat-ap-plus`'s own published docs
([`AgenticEntity`](https://nfdi-de.github.io/dcat-ap-plus/latest/elements/classes/AgenticEntity/)),
not just the source YAML — matches exactly (`id`: required `Uriorcurie`;
`other_identifier`: optional, range `Identifier`). Their docs also confirm
`Device`/`Software` as the only currently-modeled `AgenticEntity` subclasses
— matching Hendrik's own comment in Discussion #109 about why those two
specifically ("some people argue about whether both concepts can be
considered to be a `foaf:Agent` and `prov:agent`").

**Check — a real instance, not just the schema.** Built the exact ORCID+IdRef
example from Discussion #109 and pushed it through validation and
conversion:

```turtle
<https://orcid.org/0000-0002-1825-0097> a prov:Agent ;
    dcterms:title "Josiah Carberry" ;
    adms:identifier [ a adms:Identifier ;
            dcterms:title "IdRef" ;
            skos:notation "069774160" ] .
```

Matches the discussed pattern exactly: the ORCID URI is the subject itself
(not a separate `id` property triple — `id`-as-subject is how LinkML
identifier slots serialize, confirmed by every instance converted this
session, not just this one), IdRef sits alongside as a secondary
`adms:identifier`.

**Result: confirmed** for `AgenticEntity` itself.

**A real gap this surfaced, worth flagging: `Agent` has *neither* `id` nor
`other_identifier` at all — not even a thin version.** Checked directly
against `dcat-ap-plus`'s own class definition, not inferred: `Agent`'s
entire slot list is `[name, type]`. This matters here specifically because
`HealthAgent`/`HealthPublisherAgent` — the classes this port already built
for `hdab`/`custodian`/`publisher` — specialize `Agent`, not `AgenticEntity`.
Concretely: there is currently no way to record a ROR ID (or any identifier
at all) for the Health Data Access Body or a dataset's custodian, even
though those are exactly the kind of organizations you'd want to identify
precisely. Worth deciding, not silently working around: either raise this
with the `dcat-ap-plus` maintainers (a natural companion to the
`Attribution`-has-no-`agent` and `Kind`-had-a-disconnected-shape findings —
same pattern, a class shipped thinner than its real-world use needs), or add
`id`/`other_identifier` locally on `HealthAgent`/`HealthPublisherAgent`
specifically, the same way `contact_point` was locally recovered in §Porting
#2 — except this time there's no existing HealthDCAT-AP shape to recover it
from; it would be a genuinely new addition, which is a bigger call than a
mechanical fix and shouldn't be made silently here.

**Methodological note, worth remembering for the rest of this document and
beyond:** `SchemaView.induced_slot(name, class_name)` does **not** reliably
signal "is this slot actually applicable to this class" — called with a
slot name a class doesn't really use, it can still return a plausible-looking
generic fallback instead of raising. This produced a real false trail while
building this section (`Agent.id`/`Agent.other_identifier`/`Agent.contact_point`
all appeared to "exist" via this call, with values that turned out to be
generic top-level defaults, not real class-applicable slots). The reliable
check is `class_induced_slots(class_name)` and checking *membership* in its
result — used throughout §1 already, and used to catch this specific false
trail once it looked suspicious.

## 4. `qualified_attribution` (Entity-side, `Dataset`) — does it actually work?

**Claim going in:** `dcat-ap-plus`'s own `Attribution` class has only
`title`/`description` — `agent`/`had_role` were never wired up, confirmed
directly (§Porting also references this). Re-confirmed here: neither
`Attribution` nor `qualified_attribution` appear anywhere in HealthDCAT-AP's
own SHACL either — this is a generic `dcat-ap-plus` gap, not something
HealthDCAT-AP could have fixed even if it wanted to.

**A real architecture question this raised, resolved before fixing
anything:** `HealthStudy-DCAT-AP` already built and verified this exact fix
(`DatasetAttribution`, `agent`, `had_role`) — but it can't just be copied
over mechanically, because *where* it needed to attach differs. There,
`ResearchDataset` (the class needing `qualified_attribution` narrowed) is
hand-authored directly in the main schema, so adding a sibling class in the
same file was trivial. Here, `HealthDataset` is *mechanically generated* by
the port script into `healthdcat_ap_non_public.yaml` — LinkML has no clean
way to layer more `slot_usage` onto an already-imported class from the
hand-authored main schema, and hand-editing a file marked "generated, do not
edit" would just get silently wiped on the next port run. Resolved by
extending the port script itself with an explicit, clearly-labeled
completion step (same pattern as the `dcatap:` prefix fix) — applied
programmatically, survives regeneration, but honestly documented as *not*
derived from HealthDCAT-AP's SHACL, unlike everything else the script
produces.

**Fixed, then corrected against HealthDCAT-AP's own real example.** First
pass reused `HealthStudy-DCAT-AP`'s exact design as-is (`agent`: `prov:agent`
→ `AgenticEntity`, `had_role`: `dcat:hadRole` → `Role`), flagging the
`AgenticEntity`-vs-`Agent` choice as an open, unresolved nuance. It wasn't
just a nuance — checking HealthDCAT-AP's own real documentation example
(release-7, `#provqualifiedAttribution`, fetched directly) turned up two
real mismatches:

```turtle
<https://fair.healthdata.be/dataset/...> a dcat:Dataset ;
    prov:qualifiedAttribution [ a prov:Attribution;
        dcat:hadRole <https://standards.iso.org/iso/19115/resources/Codelists/gml/CI_RoleCode.xml#processor>;
        prov:agent [ a foaf:Agent, foaf:Organization; dct:type <...>; foaf:name "Germany processor"; foaf:homepage <...>; foaf:mbox <...> ]
    ] .
```

1. `prov:agent`'s value is typed `foaf:Agent, foaf:Organization` — no
   `prov:Agent` at all. `qualified_attribution` is `Dataset`'s own
   Entity-side mechanism, so its agent should be Entity-scoped (`Agent`),
   matching `Dataset.publisher`/`creator`'s own range — not `AgenticEntity`
   (Activity-scoped, correct for `Association`'s agent, wrong here). Split
   into two separate slots: `attribution_agent` (`Agent`, for
   `DatasetAttribution`) and `agent` (`AgenticEntity`, for `Association`,
   §5) — conflating them under one shared slot was the original mistake,
   inherited unquestioned from `HealthStudy-DCAT-AP`.
2. `dcat:hadRole`'s value is a bare URI into an external codelist (ISO
   19115 `CI_RoleCode`), not a nested `dcat:Role` object with
   `title`/`description`. Tried `range: Role` first — a bare URI failed
   validation ("not of type object"). Tried `any_of: [{range: Role},
   {range: uriorcurie}]` next — the bare URI then validated, but broke the
   object form entirely, regardless of which alternative was listed first
   (tested both orderings). A class-plus-scalar `any_of` union not reliably
   supporting both shapes matches exactly what NFDI4Chem's own paper flagged
   for union ranges in general — not a fluke. Settled on `range: uriorcurie`
   with `values_from` pointing at the real ISO 19115 codelist — simpler than
   forcing a union, and the *only* shape the one real example actually uses,
   so there was no evidence the object form was ever needed in practice.
   Renamed `had_role` → `attribution_had_role` along the way: the bare name
   collided with `dcat-ap-plus`'s own pre-existing top-level `had_role` slot
   (`ValueError: Conflicting URIs for item: had_role`, hit by actually
   running it, not predicted).

Corrected real instance, converted end to end:

```turtle
[] a prov:Attribution ;
    dcat:hadRole <https://standards.iso.org/iso/19115/resources/Codelists/gml/CI_RoleCode.xml#processor> ;
    prov:agent [ a foaf:Agent ; foaf:name "Germany processor" ] .
```

Now a structural match to the real example (bare codelist URI, `foaf:Agent`
typing) rather than a plausible-looking approximation. `multivalued: true`/
`inlined_as_list: true` were restated explicitly on `HealthDataset`'s
`qualified_attribution` `slot_usage` override, applying the lesson already
learned in `HealthStudy-DCAT-AP` (a range-only override without restating
those breaks the generated `__post_init__` even when the values don't
actually change) — not rediscovered the hard way this time.

**Result: confirmed**, and now actually matching the one real example
available, not just structurally plausible. Worth remembering: a design
"already proven" in a sibling repo is proven against *that repo's* test
data, not automatically against the real spec — worth re-checking against
primary sources even when reusing a working pattern.

## 5. `qualified_association` (Activity-side, symmetric via `carried_out_by`/`prov:wasAssociatedWith`) — readiness

**Claim going in:** `dcat-ap-plus` has no `Association` class at all (only
built the Entity-side `Attribution` pattern, and even that only as a stub —
confirmed absent, not assumed, same grep-everything approach as the other
findings in this document). Open question: does building `Association`
belong in this merge layer, or is it specific enough to defer to the
specialization repo?

**`Association` itself belongs here** — the generic PROV-O completion, same
reasoning as `DatasetAttribution` (§4). Built in the main hand-authored
schema (not the port script's completion step, unlike `DatasetAttribution`
— `Association` has no dependency on anything the port generates):
`is_a: SupportiveEntity`, `class_uri: prov:Association`, `agent`
(`prov:agent` → `AgenticEntity` — correctly Activity-scoped here, unlike
`DatasetAttribution`'s Entity-scoped `attribution_agent`, per §4's
correction) and `association_had_role` (`prov:hadRole` → `uriorcurie`,
`values_from` the same ISO 19115 `CI_RoleCode` codelist — same fix as
`attribution_had_role` in §4, same reason: a bare URI is what
HealthDCAT-AP's real examples actually use, and a class-plus-scalar
`any_of` union doesn't reliably validate both shapes).

**A real gap caught by the user, not this document's own checks: the class
existed, but the mechanism connecting anything to it didn't.**
`qualified_association` — the slot that actually makes `Association`
reachable from an Activity — was never defined at all. The original framing
here ("narrowing `qualified_association` onto a specific class doesn't
belong in this merge layer") quietly slid into "so don't define the slot
either," which doesn't follow: the slot itself needs no class to attach
to — it's new, not an override of an existing `dcat-ap-plus` slot, so its
`range: Association` can be set directly at the top level, with zero
dependency on any Activity-side class existing yet. That's exactly the
"ready to use, only needs specializing" schema the downstream repo needs,
consistent with the user's own framing of what this merge layer is for.
Fixed:

```yaml
qualified_association:
  slot_uri: prov:qualifiedAssociation
  range: Association
  multivalued: true
  inlined_as_list: true
```

The specialization repo can now add `qualified_association` to any
`is_a: DataGeneratingActivity` class's own `slots:` list and get the
correct range immediately — no schema work needed there just to make the
mechanism usable, only to define what its own Activity-side class actually
looks like.

Real instance, converted end to end:

```turtle
<https://ror.org/00k4n6c32> a prov:Agent ;
    dcterms:title "Example Funding Agency" .

[] a prov:Association ;
    prov:agent <https://ror.org/00k4n6c32> ;
    prov:hadRole <https://standards.iso.org/iso/19115/resources/Codelists/gml/CI_RoleCode.xml#funder> .
```

**Result: confirmed**, and corrected on the actual scope question at the
time: not "defer everything Activity-related," but "defer only what
genuinely needs a class that doesn't exist yet." `Association` and
`qualified_association` were both fully usable already; only the class
that *references* `qualified_association` was left to the specialization
repo.

**That narrowest deferred piece was itself built here once a real need
appeared** — a request for a full worked example with `AgenticEntity`s on
`Activity`s (PI/sponsor/funder), the same kind of thing this whole
document keeps testing rather than assuming works.
`AssociatedDataGeneratingActivity` (`health_dcat_ap_plus.yaml`) is
`DataGeneratingActivity`, `is_a`, same `class_uri`, with
`qualified_association` added to its own `slots:` — exactly as generic and
health-agnostic as `Association` itself, so building it doesn't cross the
line that was actually meant (no health-specific content, just the one
slot that makes the already-generic mechanism reachable from a real
Activity). Couldn't be done by narrowing `HealthDataset.was_generated_by`'s
declared range directly onto it — `HealthDataset` lives in the generated
`healthdcat_ap_non_public.yaml`, which doesn't import this file (only the
reverse), and reopening an already-imported class's `slot_usage` throws
"Conflicting URIs" regardless of which file tries it (confirmed elsewhere
this session). Used directly instead:
`tests/test_shacl_validation.py`'s fixture-construction helper
pre-constructs each `was_generated_by` entry as a real
`AssociatedDataGeneratingActivity` instance before `HealthDataset(**data)`
runs — `_normalize_inlined_as_list`'s own `isinstance(list_entry,
slot_type)` fast path (confirmed by reading its source directly) accepts
an already-built subclass instance as-is, no schema-level range narrowing
needed at all.

Full worked example — `tests/data/problem/valid/HealthDataset-shacl-full.yaml`'s
`was_generated_by`, three real ISO 19115 `CI_RoleCode` roles (not
invented):

```turtle
<https://example.org/activity/cancer-registry-collection-2024> a prov:Activity ;
    dcterms:title "Cancer registry data collection process" ;
    prov:qualifiedAssociation
        [ a prov:Association ;
            prov:agent <https://orcid.org/0000-0002-1825-0097> ;
            prov:hadRole <https://standards.iso.org/iso/19115/resources/Codelists/gml/CI_RoleCode.xml#principalInvestigator> ],
        [ a prov:Association ;
            prov:agent <https://ror.org/00k4n6c32> ;
            prov:hadRole <https://standards.iso.org/iso/19115/resources/Codelists/gml/CI_RoleCode.xml#sponsor> ],
        [ a prov:Association ;
            prov:agent <https://ror.org/03yrm5c26> ;
            prov:hadRole <https://standards.iso.org/iso/19115/resources/Codelists/gml/CI_RoleCode.xml#funder> ] .

<https://orcid.org/0000-0002-1825-0097> a prov:Agent ;
    dcterms:title "Dr. Maria Santos" .
```

Checked against both shape sets in §6 as part of the same fixture, not
separately: zero new violations against either — our own generated SHACL
has no conflicting shape for `prov:Agent`/`prov:Association`/
`prov:qualifiedAssociation` (`Association`/`AgenticEntity` are
hand-authored, no base `dcat-ap-plus` class collides with them the way
`Dataset`'s own fields did in §6), and HealthDCAT-AP's real shapes
genuinely never reach the Activity side at all (the same finding already
confirmed in §1 Check b) — so real Activity-side content adds nothing new
to validate against there either.

## 6. Real SHACL validation — does a real instance actually conform?

Everything above verifies the *schema*: shapes of classes and slots, checked
via `SchemaView` introspection and `linkml-validate`'s JSON-schema-derived
checks. None of that can see what real SHACL enforces —
`sh:nodeKind`/IRI-vs-literal, `sh:class` membership, `sh:hasValue`,
cardinality nested inside sub-shapes. `tests/test_shacl_validation.py`
closes that gap: it builds a comprehensive `HealthDataset` instance (a
cancer registry dataset with agents, activities, entities, attribution,
and qualified associations (PI/sponsor/funder, §5) —
[tests/data/problem/valid/HealthDataset-shacl-full.yaml](https://github.com/portail-fresh/Health-DCAT-AP-plus/blob/main/tests/data/problem/valid/HealthDataset-shacl-full.yaml)),
dumps it to real RDF via `rdflib_dumper.as_rdf_graph`, and runs `pyshacl`
against it twice: once against our own generated SHACL, once against
HealthDCAT-AP's real, official upstream `.ttl` shapes directly (cloned
locally at `repos/healthdcat-ap`, per README.md) — two independent
questions ("is our merge self-consistent?" and "does the dataset portion
still conform to the spec it was ported from?").

Both runs produce real violations. Rather than requiring conformance
outright, the tests compare the exact set of violation *signatures*
(severity, SHACL constraint component, result path) against an explicit,
commented allowlist in the test file — a genuinely new violation fails the
test (a real regression), and so does fixing a known one (a prompt to
prune the allowlist), so the allowlist stays an accurate, living record of
what's actually still broken. Two real, structural port bugs came out of
the first run, not visible to any check above — **both now fixed and
verified** (the real-shapes violation count dropped from 31 to 20; every
`NodeKind`, `sh:hasValue`, and `contactPoint` finding below is confirmed
gone from the allowlist):

- **Vocabulary-bound slots kept class-object ranges.** Every
  `values_from`-bound slot this repo ported (`theme`, `health_category`,
  `health_theme`, `access_rights`, `frequency`, `has_coding_system`,
  `language`, `type`, `conforms_to`) ranged over a nested class (`Concept`,
  `RightsStatement`, `Frequency`, `Standard`, ...) inherited from
  `dcat-ap-plus` or added by the port, instead of the bare IRI the real
  shapes require (`sh:nodeKind sh:IRI`, confirmed directly in
  `non-public-shapes.ttl`/`mdr-vocabularies.shape.ttl` — 25 of 27
  vocabulary-bound property shapes there carry it; the 2 real exceptions,
  `dct:publisher` and `prov:wasGeneratedBy`, correctly stay nested/inlined
  objects and were confirmed *not* touched by the fix). Same lesson as
  `attribution_had_role` in §4, except it turns out that fix should have
  generalized to every vocabulary-bound field, not just that one —
  `values_from` correctly recorded *which* vocabulary to point to, but
  never corrected the range to match. **Fixed** in
  `parse_vocabulary_restrictions`/`main()` (the port script): every
  vocabulary binding whose source property shape also carries
  `sh:nodeKind sh:IRI` now forces `range: uriorcurie` in the generated
  `slot_usage`. Two sharper instances of the same family, also now
  resolvable since the range supports a plain IRI: `dct:accessRights`
  requires `sh:hasValue <.../access-right/NON_PUBLIC>` exactly (the test
  fixture now supplies it directly), and `dcat:theme` must include the
  fixed `.../data-theme/HEAL` term specifically (ditto).
- **`HealthAgent`/`HealthPublisherAgent` reused the wrong contact-point
  predicate.** `hdab`/`custodian`/`publisher` reused `dcat-ap-plus`'s own
  `contact_point` slot, hardwired to `dcat:contactPoint` (confirmed via
  `SchemaView.induced_slot`) — root cause: `cv:contactPoint`'s local name
  snake-cases to the exact same `contact_point`, and `build_linkml`'s
  classless slot-lookup fallback (needed because `HealthAgent` isn't a real
  `dcat-ap-plus` class) matched that name to the wrong, unrelated slot. The
  real `HealthAgent_Shape` requires `cv:contactPoint`
  (`http://data.europa.eu/m8g/` Core Vocabulary predicate) instead — a
  different predicate for Agent-typed contact points than for
  Dataset/Distribution's own. Same class of issue as the
  `attribution_had_role` rename in §4: a `dcat-ap-plus` slot reused where
  it doesn't actually apply. **Fixed** via a `PROPERTY_RENAME` map (same
  pattern as `CLASS_RENAME`) — `cv:contactPoint` now resolves to its own
  `agent_contact_point` slot, correctly `slot_uri: cv:contactPoint`.

Regenerating after both fixes surfaced one new, deeper finding — visible
only against our own generated shapes, not the real ones: `HealthDataset`
shares `dcat:Dataset`'s own `class_uri` with `dcat-ap-plus`'s unmodified
base `Dataset` class (the whole point of the "`Health<X>` profile"
pattern — same real-world type, tighter shape). Confirmed directly by
querying our generated SHACL: `sh:targetClass dcat:Dataset` now carries
*two* `sh:property` shapes for `dct:accessRights` (and
`accrualPeriodicity`/`language`/`theme`/`type`) — `dcat-ap-plus`'s own
original `RightsStatement`-classed one, untouched, plus `HealthDataset`'s
new `uriorcurie`/`nodeKind`-IRI one — and a bare IRI can't satisfy both at
once. Every earlier profile narrowing (e.g. `contact_point` →
`HealthKind`) was a subclass tightening, compatible with the base shape;
this is the first one where the override is a genuinely different,
mutually exclusive value shape (object vs. scalar) on the *same*
`class_uri`, which "layer a stricter shape on top" can't reconcile by
itself.

> **Corrected 2026-10-21 (fourteenth finding).** "A bare IRI can't satisfy
> both" holds for an *untyped* IRI only. An IRI typed `a dct:RightsStatement`
> satisfies the class check and the bare-IRI check at once — which is what
> HealthDCAT-AP's own example does. The tests left the terms untyped, and the
> conflicts counted below (and the allowlist entries standing for them) were
> largely that artefact.

**Investigated further, not treated as a one-off.** Querying every
`(sh:targetClass, sh:path)` pair in our generated SHACL for more than one
disagreeing value-shape combination turns up 26 such conflicts — 17 of
them freshly caused by the vocab-range fix, spanning five classes, not
just `HealthDataset`: `Catalog/language`, `Catalog/publisher`,
`Catalog/spatial`, `DataService/accessRights`, `DataService/format`,
`Dataset/accessRights`, `Dataset/accrualPeriodicity`, `Dataset/conformsTo`,
`Dataset/language`, `Dataset/spatial`, `Dataset/type`, `Dataset/theme`,
`Distribution/availability`, `Distribution/format`,
`Distribution/language`, `Distribution/status`. So this isn't a one-off:
it will recur every time a future `Health<X>` tightening swaps a value's
shape (object → scalar) rather than just narrowing it — and that's exactly
the pattern HealthDCAT-AP's real spec uses for essentially every
controlled-vocabulary field.

The important question was *why* — is `dcat-ap-plus` wrong to model these
as nested objects, or is this real, and if real, does it mean our own
generated SHACL should be made clean? Checked directly, not assumed:
`dcat-ap-plus`'s own schema gives `Dataset.access_rights` `range:
RightsStatement` and `Dataset.frequency` `range: Frequency` with no
rationale comment either way — this is `dcat-ap-plus` faithfully
reflecting *plain DCAT-AP's own* standard convention (DCAT-AP itself
genuinely models `dct:accessRights`/`dct:accrualPeriodicity` as objects).
HealthDCAT-AP's real spec then requires bare IRIs for the same predicates
— a real divergence between the two specs, not a mistake either one made.
And critically: HealthDCAT-AP's own real, official validation set
(`non-public-shapes.ttl` etc., exactly what §6's real-shapes test
validates against) is never combined with plain DCAT-AP's own generic
`shapes.ttl` in practice — the real-shapes test is already clean, and
stays clean regardless of this finding. The conflict exists *only* in our
own self-generated SHACL, the one place that naively unions
`dcat-ap-plus`'s base `Dataset` shape with `HealthDataset`'s override —
something the real validation ecosystem never actually does either.

Given that, the options considered:

1. **Give `Health<X>` its own `class_uri`.** Rejected — HealthDCAT-AP's
   real `Dataset_Shape` targets plain `dcat:Dataset`, not a health-specific
   subtype (confirmed directly in `non-public-shapes.ttl`). A different
   `class_uri` would make our own output non-conformant to the actual
   spec — strictly worse than the cosmetic self-SHACL noise it would fix.
2. **Drop `is_a: Dataset`, keep the same `class_uri`.** Doesn't help —
   `Dataset` stays present in the compiled schema regardless (imported,
   referenced elsewhere), so `linkml generate shacl` still emits its shape
   independently. Checked directly, changes nothing.
3. **Custom SHACL generation that resolves one shape per real `class_uri`**
   (most-specific class wins). Buildable, but not more *correct* — real
   SHACL has no override semantics, so a resolved single-shape output
   wouldn't reflect what an actual SHACL processor does if it received
   both shape sources together. It would just be us inventing our own
   resolution rule to make a self-test quieter.
4. **Stop expecting our self-generated SHACL to be globally clean; let it
   be a self-consistency smell test, and treat the real-shapes test as the
   authoritative signal.** Matches what the real ecosystem already does
   (HealthDCAT-AP's own shapes are self-sufficient, never stacked with
   plain DCAT-AP's), costs nothing to implement, and is already backed by
   a passing test.

> **Corrected 2026-10-21 (fourteenth finding).** HealthDCAT-AP's own shapes
> are not self-sufficient: its files `owl:import` DCAT-AP 3.0.0's shapes and
> its validator loads them into the shape graph.

**Chosen: option 4.** This isn't a bug to fix — it's a correctly-surfaced
structural fact about how HealthDCAT-AP relates to DCAT-AP, and the
authoritative check (the real-shapes test) already reflects it correctly.
`KNOWN_OWN_SHAPES_VIOLATIONS` stays the honest, permanent record of it
rather than papering over it with an invented resolution rule.

**A third real, structural port bug, found the same way**:
`HealthAgent`/`HealthPublisherAgent` (case 2 in the port script's own
docstring — a synthetic class with no `sh:targetClass` match) never got a
`class_uri` at all. Root cause: `:HealthAgent_Shape` in the real shapes has
no `sh:targetClass` of its own — only `sh:extends :Agent_Shape` — so it's a
pure value-shape, reused via `sh:node` from `hdab`/`custodian`/`publisher`,
not an independently-targeted RDF type. The port correctly resolved
`is_a: Agent` from the `sh:extends`, but `class_uri` was only ever set from
`sh:targetClass`, which is absent here — so `HealthAgent` silently fell
back to LinkML's own auto-generated `class_uri`
(`health_dcat_ap_plus:HealthAgent`) instead of inheriting `foaf:Agent` from
its parent, the same "profile, same `class_uri` as base" pattern used
everywhere else in this port. Real instances of `hdab`/`custodian` never
actually typed as `foaf:Agent` at all — confirmed via real SHACL validation
(`HealthAgent_Shape` requires it; the dumped RDF never provided it, and
`ClassConstraintComponent "hdab"` was in `KNOWN_REAL_SHAPES_VIOLATIONS`).
**Fixed**: `build_linkml` now falls back to the resolved parent's own
`class_uri` when a class has an `is_a` (via `sh:extends`) but no
`sh:targetClass` of its own. Verified: the `hdab` finding is gone from the
real-shapes test.

Fixing it introduced one expected instance of the *same* class_uri-sharing
fact from above, this time in our own shapes: `HealthAgent`/
`HealthPublisherAgent` now correctly share `class_uri: foaf:Agent` with
`dcat-ap-plus`'s own base `Agent` — which is what makes a real `hdab`/
`custodian` value actually type as `foaf:Agent`, as it should — but that
also means `Agent`'s merged `foaf:Agent` shape now carries
`HealthAgent`'s required `agent_contact_point` constraint too, which bleeds
onto *every* `foaf:Agent`-typed node in the graph, including
`DatasetAttribution.attribution_agent`'s plain `Agent` value (§4), which
has nothing to do with `HealthAgent` and shouldn't need a contact point.
Tracked as `MinCountConstraintComponent "contactPoint"` in
`KNOWN_OWN_SHAPES_VIOLATIONS` — the same accepted limitation as everything
else in that section, not a new category of problem.

**Two more findings from the same investigation, both fully diagnosed as
non-bugs** (not schema or port issues, and not fixed, since there's nothing
to fix):

- The `MinCountConstraintComponent "value"` finding on `is_about_entity`
  isn't about `EvaluatedEntity` at all — confirmed directly: neither
  `EvaluatedEntity` nor `Entity` declares a `value` slot. `dcat-ap-plus`'s
  own `QualitativeAttribute` class does (`required: true`), and shares the
  exact same `class_uri: prov:Entity` with `Entity`/`EvaluatedEntity`/
  `AnalysisSourceData` (four distinct `dcat-ap-plus` classes, confirmed by
  grep) — the same class_uri-sharing mechanism as everything above, except
  this instance is entirely internal to `dcat-ap-plus`'s own base schema,
  with nothing to do with HealthDCAT-AP or this port at all.
- The whole `DatatypeConstraintComponent` cluster in
  `KNOWN_OWN_SHAPES_VIOLATIONS` (title/description/... and separately
  startDate/maxTypicalAge/...) is diagnosed too, in two unrelated causes,
  neither a schema bug: (a) `rdflib.Literal("x") != rdflib.Literal("x",
  datatype=XSD.string)` in rdflib itself, confirmed directly — `.datatype`
  is `None` vs. explicit — so `rdflib_dumper`'s plain-string output never
  satisfies `sh:datatype xsd:string` even though RDF 1.1 says an untyped
  literal *is* an `xsd:string`; and (b), for fields that already carry the
  exactly-correct explicit datatype and still fail (`maxTypicalAge` etc.):
  `linkml generate shacl` numbers `sh:order` per source class, restarting
  at 1 for `HealthDataset`'s own additions, and once merged onto the same
  `dcat:Dataset` shape subject (the class_uri-sharing fact again),
  `sh:order` values collide across unrelated properties — confirmed
  directly, `dcat:landingPage` and `healthdcatap:maxTypicalAge` both carry
  `sh:order 15` on the merged shape — and `pyshacl` visibly mishandles the
  collision. Reproduced in a self-contained, 948-triple extract of just
  `dcat:Dataset`'s own shape closure, independent of the rest of the
  schema, ruling out any other cause.

**A fourth and fifth real, structural port bug**, both fixed the same way,
found while building out a fuller test fixture:

- **The `dcterms:relation`/`dcterms:source`/`dcterms:conformsTo` predicate
  collision, now fixed.** `dcat-ap-plus` reuses each of these predicate
  URIs across several of its own slots (`dcterms:relation` alone maps to
  `has_qualitative_attribute` / `has_quantitative_attribute` /
  `related_resource` / `relation`), and the port script's URI→slot-name
  resolution (a single classless dict, one slot name remembered per URI)
  could only pick one, arbitrarily. `property_name_for` now resolves
  against the *current shape's own class* first — checked directly, all
  three URIs resolve unambiguously against `Dataset`'s own induced slots
  (`related_resource`, `source`, `conforms_to` respectively) — falling
  back to the classless dict only when the class doesn't resolve it either
  (a genuinely new HealthDCAT-AP class with no `dcat-ap-plus` counterpart).
  `HealthDataset.relation`/`source_metadata` are renamed to
  `related_resource`/`source` accordingly (the fixture and
  `tests/test_shacl_validation.py` updated to match); `linked_schemas` is
  renamed to `conforms_to`, correctly picking up the vocab-range fix along
  the way (it's one of the `values_from`-bound fields from §6's first
  fix).
- **`sh:severity sh:Warning` cardinality getting promoted to a hard LinkML
  `required`, now fixed.** Found chasing why `source`'s newly-correct
  resolution left it `required: true` despite `dct:source` not appearing
  anywhere in HealthDCAT-AP's *required*-tier files at all — it turned out
  to live only in `non-public-shapes_recommended.ttl`, `sh:severity
  sh:Warning`. `parse_shapes` never tracked `sh:severity` at all (only the
  separate `mdr-vocabularies.shape.ttl` parser did, for its own
  `recommended_only` comments) — every `sh:minCount` from the
  `*_recommended.ttl` files was mechanically promoted into a hard
  `required`, regardless of severity. Confirmed with real numbers, not
  assumed: `HealthDataset`'s own required-field count dropped from ~30 to
  16 once fixed (`access_rights`, `applicable_legislation`, `contact_point`,
  `dataset_distribution`, `description`, `has_structured_data`, `hdab`,
  `health_category`, `id`, `identifier`, `keyword`, `provenance`, `theme`,
  `title`, `type`, `was_generated_by`) — spot-checked several of the
  now-optional ones directly against both real shape files (`dct:source`,
  `dpv:hasPurpose`, `healthdcatap:minTypicalAge`, `healthdcatap:analytics`)
  to confirm each really is `sh:Warning`-only, not a fix that silently
  loosened something genuinely required.

One genuine bug in HealthDCAT-AP's own upstream shapes, not ours: in
`non-public-shapes.ttl`, `Dataset_Shape`'s conditional constraint ("if
`hasStructuredData` is true, must have `hasVariables`") is a bare `sh:or`
used directly as an `sh:property` value with no `sh:path` — not a
well-formed SHACL PropertyShape, which makes strict processors (`pyshacl`
included, in `advanced` mode) reject the whole file. The test works around
it (drops just that triple, asserting there's exactly one such offender so
a future upstream change would be caught) rather than fixing it — not our
file to fix. Worth raising with Mohamed Chouaiech (the file's listed
author) alongside the already-known `dcatap:` prefix typo (missing trailing
slash in `deprecateduris.ttl`/`range.ttl`/`mdr-vocabularies.shape.ttl`,
confirmed fixed in the vendored `HealthDCAT-AP_validator` copies of the
same files but not the top-level release ones), whenever that conversation
happens.

The rest of the allowlisted violations are either already-known separate
bugs reconfirmed independently (`vcard:hasEmail` must be an IRI, not a
string literal — same finding as §1 Check c, now caught by real shapes too;
the `temporal_resolution` list-repr-into-literal bug, same class as the
`frequency` multivalued-narrowing crash worked around in the test's own
fixture-construction helper) or test-fixture artifacts, not schema bugs
(the DPV/DQV `sh:class` membership checks need the real ontologies loaded
for reasoning, which this fixture doesn't attempt; most of the
`skos:inScheme` "non-EU managed concept" warnings are exactly what real
vocabulary term IRIs would resolve, expected to mostly disappear once the
vocab-range bug above is fixed and the fixture switches from fabricated
`skos:Concept` blank nodes to real term IRIs).

**Result: five real, structural port bugs found that no prior check in
this document could see — all five fixed and verified (real-shapes
violations: 31 → 20 → 19 → 20, the last uptick a single benign, expected
`sh:Warning` finding, not a regression) — plus two findings fully
diagnosed as non-bugs (one entirely internal to `dcat-ap-plus`'s own base
schema, one a two-cause rdflib/pyshacl tooling nuance), one confirmed
upstream bug (not ours), and one settled architectural question, all
formalized as a permanent regression test** (`just test` runs it; the
upstream-shapes half skips gracefully if `repos/healthdcat-ap` isn't
cloned locally) so future port-script or schema changes get checked
against real SHACL automatically instead of ad hoc.

## 7. Closing the loop: cross-checking against the real world, and one merged validation profile

§6 above left the real-shapes count at 20, the honest, understood state as
of 2026-08-25. The work below (2026-08-26 – 2026-08-28) didn't stop
there: cross-checking against a genuinely independent source (Sciensano's
own official hosted HealthDCAT-AP validator, and HealthDCAT-AP's own
official worked example) found two more invented-term bugs and two more
real, structural port/tooling bugs — and, more significantly, replaced
"two separately-scoped reports" with **one merged shapes graph**, the
shape a real downstream data producer would actually validate against.

### Cross-checking against Sciensano's own official validator

Pasting `examples/HealthDataset-full-example.ttl` into
[healthdcat-validator.sciensano.be](https://healthdcat-validator.sciensano.be)
reported zero violations — a real discrepancy against this repo's own
12-known-violations `pyshacl` result at the time, worth reconciling, not
dismissing. Root-caused directly: Sciensano's tool is an ITB instance
whose exact config is checked into the *official* HealthDCAT-AP repo
itself
(`public/releases/release-7/html/shacl/HealthDCAT-AP_validator/config/rdf-validator/ehds/`),
confirmed to load the identical 5 shape files this repo's own real-shapes
test already does. The real difference: `validator.preloadOwlImports =
true` merges real, populated vocabulary catalogue graphs (health-theme,
healthcategories, coding-system, ...) into every validation run
automatically — far more complete than the small, hand-curated snapshot
this repo carried at the time. Reproducing that mechanism
(`_official_vocabulary_catalogue_graph`, later replaced by the faster
`_referenced_terms_closure_graph` — see below) surfaced that four of the
fixture's own term references were themselves invented, not just
unverifiable:

- `healthcategories/ONCOLOGY` doesn't exist — `healthcategories` is EHDS
  Article 51's *data category* list (genetic data, claims data, registry
  data, ...), not a disease/specialty list. Fixed to `PHDR` ("data from
  population-based health data registries").
- `health-theme/CANCER` doesn't exist — the real code is
  `CANCER_DISEASE`.
- `coding-system/ICD_O_3` (underscored) doesn't exist — the real code is
  hyphenated, `ICD-O-3`.
- `dataset-type/EXPLOITABLE` doesn't exist — fixed to `STATISTICAL`, the
  real code that actually fits an aggregate incidence registry.

All four confirmed against the real cached catalogue directly, not
assumed. Fixing them, plus merging the real catalogue in as a validation
aid, brought the real-shapes count from 20 down to 5.

> **Corrected 2026-10-21 (fourteenth finding).** "Identical 5 shape files" was
> incomplete: the validator also loads the DCAT-AP shapes those files
> `owl:import`. And the hosted validator's release-7 type reports success for a
> bare `<x> a dcat:Dataset`, so its "zero violations" on this example was not
> evidence of conformance.

### A fifth invented reference, found the same way: `conformsTo`

`dct:conformsTo` pointed at a local, instance-specific schema URI
(`https://example.org/schemas/cancer-registry-v1`) — a legitimate *kind*
of value (the shape's own message: "if no match is found, inform the
vocabulary maintainer"), but also genuinely improvable: `FHIR` is a real
`skos:Concept` + `dct:Standard` member of HealthDCAT-AP's own `standard`
vocabulary (confirmed directly against `standard.rdf`), and a cancer
registry plausibly does conform to FHIR as an exchange format. Swapping it
in cleared `conformsTo`'s own violation and both of its nested
`sh:detail` results, dropping the real-shapes count from 5 to 2.

### Vendoring HealthDCAT-AP's own official worked example

`examples/reference/example-healthdcat-dataset.ttl` (HealthDCAT-AP's
release-7 spec's own comprehensive example, copied in verbatim — CC-BY
4.0, European Union — since the sibling checkout it came from is
gitignored) turned out to be more than a curiosity. Reading it directly
revealed the real, sanctioned convention for external vocabulary terms in
a self-contained example: a bare `<term> a <Class> .` triple for terms
whose real shape checks a simple `sh:class` constraint (`RightsStatement`,
`LinguisticSystem`, `Frequency`, `MediaType(OrExtent)`, `Standard`,
`Location`, `LegalResource`), and *nothing* for terms checked via the
richer `skos:inScheme`/ConceptScheme mechanism (`healthCategory`,
`healthTheme`, `dataset-type`, `publisher-type`, `health-activity`) — even
the official example doesn't self-supply that second kind of support,
confirming the gap `_referenced_terms_closure_graph` exists to fill is
real, not an artifact of this repo's own port. `scripts/gen_example.py`
now mirrors this convention for our own example, with each of its 6 stub
triples individually confirmed against a real declared range or shape,
not copied blindly.

### One merged shapes graph, not two separate reports

The two-report split (own-shapes / real-shapes) was always a testing
convenience, not the shape a real downstream user should have to work
with. `scripts/gen_merged_shacl.py` builds ONE shapes graph instead: the
real HealthDCAT-AP shapes for the Dataset/Distribution/Agent/Catalog side,
plus this repo's own generated shapes for everything else
(Activity/Association/Attribution/Entity), committed as
`docs/schema/health_dcat_ap_plus.merged-shacl.ttl` (regenerate via `just
gen-shacl`) and covered by `test_dataset_conforms_to_merged_shacl`.

A naive union doesn't work — confirmed directly, this is the *same*
class_uri-sharing conflict already diagnosed above (§6), just encountered
from the merge side instead of the self-generated-SHACL side. The fix
filters our own generated NodeShapes for any class the real shapes
already own, via two mechanisms:

1. **Self-maintaining**: any class our own shapes target via
   `sh:targetClass` that the real shapes *also* target via
   `sh:targetClass` gets dropped. Since specialization work only ever
   adds new Activity-side classes and never touches Dataset/Distribution/
   Agent/Catalog, this half of the filter never needs updating as the
   schema grows.
2. **Explicit, individually justified**: `foaf:Agent` (the real shapes
   cover it too, but via `sh:node` reference from Dataset's own
   `hdab`/`custodian`/`publisher` property shapes, not `sh:targetClass` —
   confirmed by grepping `non-public-shapes.ttl` directly) and 15
   externally-authored vocabulary/standard/codelist stub classes
   (`skos:Concept`, `dct:Standard`, `dpv:LegalBasis`, ...) whose own
   `sh:closed`, narrow-allowlist shapes exist only to type-check an
   *inline stub* we might construct ourselves — confirmed directly:
   merging real, richly-labeled external vocabulary content against our
   own `skos:Concept` shape produced dozens of false
   `ClosedConstraintComponent` violations (real `skos:altLabel`/
   `notation`/`exactMatch` properties against a 2-3-property allowlist)
   the first time own-shapes and real vocabulary content were validated
   together — never visible before, since the own-shapes-only test never
   merged in any external vocabulary content.

Validating the huge (~208k-triple) vocabulary catalogue directly as data
alongside the larger merged shapes graph turned out to be pathologically
slow (multiple minutes, not converging) — `_referenced_terms_closure_graph`
replaced the full-catalogue merge everywhere: extract just the describing
triples for whatever the data graph actually references (any URI object
that's also a subject in the catalogue), automatically, no hardcoded term
list. Same correctness, sub-second instead of unbounded.

Final result, confirmed empirically: `KNOWN_MERGED_SHAPES_VIOLATIONS` is
4 signatures — the union of the real-shapes side's one remaining
deliberate finding (`hasQualityAnnotation`, below) and three already-known
own-shapes-side artifacts (`value`, `title`, and a newly-isolated `type`
finding — see next section) that simply hadn't been visible in the same
report as the real-shapes findings before.

### A sixth and seventh real, structural bug: `dct:source`'s eager nested construction

`dct:source`'s own real shape carries no class or nodeKind restriction at
all (confirmed: absent from `non-public-shapes.ttl`, only a
`sh:Warning`-severity `minCount` in the `_recommended` file) — but this
repo's own port correctly *recovers* `range: HealthDataset` for it anyway
(the same "independently `sh:targetClass`-shaped elsewhere" mechanism
`cv:contactPoint` already relies on, §6) — a real, correct constraint.
Combined with `dcat-ap-plus`'s own `inlined_as_list: true` (inherited
unchanged), this forced eager construction of a full nested `HealthDataset`
object for what HealthDCAT-AP's own release-7 usage note ("the source
Dataset must be fully described" — separately) and its own official
worked example both confirm should be a bare, independent reference.

Two real fixes, not a workaround:

- **`scripts/port_healthdcat_ap_shacl_to_linkml.py`**:
  `_FORCE_NON_INLINED_ON_RECOVERED_RANGE` forces `inlined_as_list: false`
  for `source` specifically when the recovery mechanism fires — not a
  general rule, since the identical mechanism correctly keeps
  `cv:contactPoint` inlined (a real compositional sub-object, unlike
  `source`).
- **`scripts/patch_post_init_shielding.py`**: fixing the above exposed a
  real, distinct gap in `compute_shield_map` — it only ever compared
  `range`/`multivalued` between a narrowed slot and its parent, never
  `inlined`/`inlined_as_list`. Since `HealthDataset` is a genuine subclass
  of `Dataset`, the range-compatibility check judged the narrowing "safe"
  even though the *representation* (bare string vs. keyed dict) changed —
  the parent's own generated `__post_init__` still tried to
  key-construct a full object from a bare string and crashed. Now
  checked independently of range compatibility.

Fixing this let `dct:source` genuinely accept a bare URI, dropping the
real-shapes count from 2 to 1, and surfaced one new, fully-expected,
purely self-testing violation in `KNOWN_OWN_SHAPES_VIOLATIONS`: our own
port's recovered `sh:class HealthDataset` constraint on `source` still
applies there (unlike the real shapes, which never had it) — the
fixture's placeholder source URI correctly has no local `rdf:type` of its
own, matching the real convention exactly.

### An eighth finding, not ours to fix: `ClassifierMixin`'s `rdf_type` collision

Filtering `HealthDataset`'s own conflicting shape out of the merged graph
(above) let a *different*, previously-hidden finding surface on its own:
every `prov:Activity`/`prov:Entity`-typed node fails a `ClassConstraintComponent`
check on `rdf:type` against `schema:DefinedTerm`. Traced directly to focus
and value nodes, not guessed: the value being checked is literally the
node's own class-typing triple (e.g. `<activity> rdf:type prov:Activity`),
not a separately-set classification value. Root cause: `dcat-ap-plus`'s
own `ClassifierMixin` mixes an `rdf_type` slot into every
`Activity`/`Entity`/`AgenticEntity`/`Plan`/`Surrounding` class with
`slot_uri: rdf:type` — the *same* predicate LinkML/`rdflib_dumper` already
uses to assert the node's own class, so SHACL can't tell the two triples
apart. A real, pre-existing `dcat-ap-plus` schema quirk, not something
this repo's port introduced or can fix locally; it previously shared its
`(severity, component, path)` signature with the already-diagnosed
`HealthDataset`/`dct:type` conflict (§6) and was never visible as a
distinct finding until the merged-shapes filtering separated the two.
Flagged for the `dcat-ap-plus` maintainers alongside the Association
proposal (Discussion, in progress) rather than worked around here.

### A ninth finding: `hasQualityAnnotation` was genuinely fixable after all

The "single-slot stub classes always collapse to a bare URI reference"
diagnosis, repeated above (§6) and carried as a permanent, deliberate
limitation for months, turned out to be imprecise. Reproduced directly, in
isolation: an inlined class with *only* an identifier slot still gets its
own `rdf:type` triple correctly asserted on dump — slot count was never the
real cause. The actual, much narrower cause: `has_quality_annotation`'s own
generated `slot_def` (built by the port script's generic per-property walk,
same as any other genuinely-new multivalued slot) never set
`inlined_as_list` at all — unlike `qualified_attribution`, which always
carried an explicit, hand-authored override for exactly this. Without it,
LinkML defaults to treating list entries as bare-identifier references,
since `QualityCertificate` has an identifier slot.

Fixed the same way `qualified_attribution` already was: a second
hand-authored `slot_usage` override in
`scripts/port_healthdcat_ap_shacl_to_linkml.py`, setting
`inlined_as_list: true` for `has_quality_annotation` specifically —
deliberately *not* applied to `has_legal_basis`/`has_personal_data`/
`has_purpose`, the other three externally-referenced-but-unshaped stub
ranges (`LegalBasis`/`PersonalData`/`Purpose`), which correctly stay bare
references to real, externally-governed DPV vocabulary terms (e.g.
`dpv:LegalObligation`) — inlining those would wrongly imply we're meant to
locally describe someone else's vocabulary concept. A quality certificate
is different in kind: the dataset publisher's own assertion about their
own dataset, exactly the kind of thing that should be locally, richly
describable. The fixture now supplies `has_quality_annotation` as
`- id: <uri>` instead of a bare string, and the dumped RDF now correctly
carries `<uri> a dqv:QualityCertificate .` with no separate stub-merging
needed anywhere.

This also retroactively resolves the earlier "not reproduced on
Sciensano's own hosted validator, reasons not yet understood" open
question from the `conformsTo`/FHIR section above — moot now that our own
construction is fixed, not something that needed a separate explanation
after all.

### Result

Two more invented/local vocabulary references found and fixed
(`healthCategory`/`healthTheme`/`hasCodingSystem`'s four codes via the
Sciensano cross-check, `conformsTo` via the official example), three more
real, structural bugs found and fixed (`dct:source`'s eager inlining, in
two separate scripts, and `hasQualityAnnotation`'s missing
`inlined_as_list`), two more real bugs found, diagnosed, and flagged
upstream to LinkML directly (not fixable from here — see "A tenth
finding" below), and the two-report testing convenience replaced with one
merged, production-shaped validation profile. Final state, all formalized
as permanent regression tests (`just test` runs all three):
`KNOWN_OWN_SHAPES_VIOLATIONS` 14 (down from 30 — see "A tenth finding"
below for where 17 of those went), `KNOWN_REAL_SHAPES_VIOLATIONS` **0** —
the HealthDataset portion of this fixture fully conforms to HealthDCAT-AP's
real, official upstream SHACL shapes — and `KNOWN_MERGED_SHAPES_VIOLATIONS`
2 (`type`, `value` — both real LinkML `ShaclGenerator` bugs, diagnosed,
reproduced standalone, and filed
[upstream](https://github.com/linkml/linkml/issues/3931); neither fixable
from here). Mirrored in ResHealth-DCAT-AP with its own broader schema
(adds `ResearchStudy`/`InterventionalStudy`/`ObservationalStudy`) —
confirmed empirically, not just expected, that its own new classes
introduce zero new violations against any of the three shapes graphs
either.

### A tenth finding: `title` was never an `rdflib`/`pyshacl` quirk at all

For months, `title` (and 16 sibling entries across `KNOWN_OWN_SHAPES_VIOLATIONS`
and `KNOWN_MERGED_SHAPES_VIOLATIONS`) carried a confident-sounding
diagnosis: `rdflib.Literal("x") != rdflib.Literal("x", datatype=XSD.string)`
in rdflib itself, so `rdflib_dumper`'s plain-string output never satisfies
an explicit `sh:datatype xsd:string`, even though RDF 1.1 says an untyped
literal *is* one. A second group (`startDate`, `maxTypicalAge`,
`temporalResolution`, and others) carried a completely different
diagnosis: an `sh:order` collision between merged property shapes,
confirmed by directly querying the shapes graph and finding two shapes on
the same subject both claiming the same `sh:order`.

Both diagnoses were wrong — the same way the earlier "single-slot stub
classes always collapse" belief was (see the `hasQualityAnnotation`
section above). Prompted by the user directly asking whether the `title`
finding was also worth reporting upstream, re-verifying it from scratch
rather than trusting the standing comment turned up something neither
prior investigation had actually checked: what RDF term the failing
`sh:datatype` constraint itself pointed at.

**Direct reproduction, not assumed.** A synthetic schema with the exact
same shape (`sh:datatype xsd:string`, plain in-memory `Literal("hello")`,
no explicit datatype) validated *cleanly* — contradicting the standing
"untyped literal" diagnosis outright. So the real fixture's own generated
shapes graph was queried directly instead of reasoning about it:

```python
sv = SchemaView("src/health_dcat_ap_plus/schema/health_dcat_ap_plus.yaml")
g = _merged_shapes_graph()
for dt in g.objects(subject_shape, SH.datatype):
    print(repr(dt), len(str(dt)))
# rdflib.term.URIRef('xsd:string')   len: 10
```

The `sh:datatype` value was the *literal ten-character string* `"xsd:string"`
used directly as a `URIRef` — not the real, 39-character
`http://www.w3.org/2001/XMLSchema#string`. No literal, however typed,
could ever satisfy that. This is the exact same class of bug the schema's
own `prefixes:` block already documents and works around for `dcterms:`,
`dcat:`, `prov:`, and 13 others: LinkML's `gen-shacl`/`gen-owl` don't
propagate an imported schema's own prefix declarations into the generated
Turtle, so every downstream schema has to manually redeclare every prefix
it (transitively) needs, or CURIEs from imported type/slot definitions
come out unexpanded. `xsd:` was simply never added to that redeclaration
list — easy to miss, because unlike every other missed prefix here, it
doesn't announce itself as a `@prefix ns1: <weird>` line in the output; it
produces a well-formed-looking but silently wrong `sh:datatype` value
instead, indistinguishable from a real interop quirk unless you go check
what the term actually is.

Confirmed the blast radius directly before fixing anything: `ShaclGenerator`
run standalone on `healthdcat_ap_non_public.yaml` (the port script's own
output) showed the same bug for `xsd:duration`, `xsd:decimal`, `xsd:date`,
`xsd:string`, `xsd:float`, `xsd:hexBinary`, and `xsd:boolean` — seven
distinct XSD types, not just `xsd:string`. That single missing prefix was
the true, unifying root cause behind every one of the 17 entries removed
this round, both the "untyped literal" group and the unrelated-looking
"`sh:order` collision" group alike; whatever the `sh:order` investigation
found was either a red herring or a second, coincidental symptom that
happened to disappear alongside the real fix.

**Fixed** by adding `xsd: http://www.w3.org/2001/XMLSchema#` to
`health_dcat_ap_plus.yaml`'s own `prefixes:` block, and to the port
script's own `PREFIXES` dict (so `healthdcat_ap_non_public.yaml`
regenerates with it too) — the exact same remedy already used for
`dcatap:`, just never extended to `xsd:`. Verified directly: zero
malformed `sh:datatype` URIs anywhere in the regenerated shapes graph, and
17 allowlist entries across both `KNOWN_OWN_SHAPES_VIOLATIONS` and
`KNOWN_MERGED_SHAPES_VIOLATIONS` went stale (the test suite's own
`_assert_known_violations` catches this automatically — a fixed bug shows
up as an assertion failure demanding the allowlist be pruned, not a
silent pass).

Unlike `type`/`value`, this one genuinely was ours to fix — an upstream
LinkML issue for the underlying "imported schema prefixes don't propagate
into generated Turtle" mechanism is a separate, open question (this
project has hit it three times now: the original `dcterms:`/`dcat:`/etc.
block, `dcatap:`, and now `xsd:`) — worth a duplicate check and a report,
tracked in `ROADMAP.md`, not done as part of this fix.

### An eleventh finding: the same prefix gap, now fatal — LinkML 1.12 meets dcat-ap-plus rc5

Picked up again on 2026-10-16 after a few weeks away: LinkML 1.12.0/1.12.1
and dcat-ap-plus v0.1.0rc5 had both been released, and `latest` — the w3id
permalink this schema imports — now serves rc5. rc5 is semantically the same
schema as rc4 (all 51 classes compared, none changed), but it renamed its own
prefix `dcatapplus` → `dcatap_plus` (same namespace IRI) and dropped the
trailing slash from its schema `id`. On LinkML 1.11.1 that would have gone
unnoticed. On 1.12 it made `ShaclGenerator.serialize()` — and with it
`gen-project`, `gen-shacl` and every SHACL test — never finish.

**The mechanism, observed rather than inferred:**

1. The prefix-propagation gap from the tenth finding
   ([linkml/linkml#3574](https://github.com/linkml/linkml/issues/3574),
   [#3933](https://github.com/linkml/linkml/issues/3933)): `dcatap_plus` is
   declared by the imported schema, not by ours, so the generator emits
   dcat-ap-plus's own `class_uri`/`slot_uri` values
   (`dcatap_plus:ClassifierMixin`, `dcatap_plus:SupportiveEntity`,
   `dcatap_plus:id`) as raw strings used as IRIs.
2. 1.12 makes `serialize()` canonicalise its output (RDFC-1.0, via
   pyoxigraph). pyoxigraph parses the graph's N-Triples dump and rejects
   exactly those three IRIs (`Invalid IRI code point ':'`, first at line 14
   of the dump). Controlled check: `dcatapplus:`, `dcatap-plus:`,
   `dcatap.plus:` and `qudt:` all parse; `dcatap_plus:` alone does not — `_`
   is not a legal URI-scheme character, so it is not an absolute IRI at all.
3. On that `SyntaxError`, `canonicalize_rdf_graph` quietly falls back to
   rdflib's `to_canonical_graph`, which did not finish on this graph. No
   error, no output.

(Worth recording how easy this was to get wrong: a first check of the eleven
IRIs one by one "showed" pyoxigraph accepting all of them, because
`pyoxigraph.parse` is lazy and the check never consumed it.)

**What the gap had been doing silently.** Scanning the generated SHACL for
IRIs without a `scheme://` found eight more unexpanded ones, under four
prefixes that dcat-ap-plus's own URIs use and this schema had never
redeclared: `qudt:` (`Quantity`, `hasQuantityKind`, `unit`), `schema:`
(`DefinedTerm`, `inDefinedTermSet`, `name`), `rdfs:Resource` and
`eli:LegalResource`. Those are syntactically legal IRIs, so nothing ever hung
or failed — they were just wrong:

- `gen_merged_shacl.py` excludes `http://schema.org/DefinedTerm` by its real
  IRI, but our own shape targeted `schema:DefinedTerm`, so the exclusion
  **never matched** and a shape the merge was written to drop shipped in the
  merged file anyway. It is excluded now — the one semantic change in the
  merged SHACL besides the IRIs themselves (old and new graphs compared
  triple by triple, not by eye).
- The shapes for `qudt:Quantity`, `rdfs:Resource` and `eli:LegalResource`, and
  every `sh:class` constraint on `qudt:Quantity` / `schema:DefinedTerm` /
  `rdfs:Resource` (11 + 34 + 1 property shapes), pointed at classes no
  instance could ever be typed with. They are real now; no allowlist entry
  changed (own 14, merged 2, real 0).
- The dumped example instance typed five resources `a <rdfs:Resource>`; it now
  says `a rdfs:Resource`.

**Fixed** by renaming the prefix and the import to `dcatap_plus` (root schema
and port script) and redeclaring the four others in both
`health_dcat_ap_plus.yaml`'s `prefixes:` block and the port script's
`PREFIXES` (so `healthdcat_ap_non_public.yaml` regenerates with them).
Afterwards: no unexpanded IRIs in the generated SHACL, OWL or JSON-LD
context, and SHACL generation takes about a second again.

**What downstream schemas need to know.** LinkML expands a *nested* import's
CURIE — this schema's own `dcatap_plus:…/schema/dcat_ap_plus` — with the
*root* schema's prefix map, not the importing file's. So a schema that
imports this one (through the w3id permalink) must itself declare
`dcatap_plus`; without it, loading fails outright with `Unknown CURIE
prefix: dcatap_plus` (observed on ResHealth-DCAT-AP the moment its sibling
checkout of this repo switched label). It should also redeclare `qudt:`,
`rdfs:`, `eli:` and `schema:` for the same unexpanded-IRI reason as above.
ResHealth-DCAT-AP did both, and a third-party specialization — or the
template repo `ROADMAP.md` sketches — should start from that prefix list. The
flip side: a downstream root that still declares only the old `dcatapplus`
breaks at load time until it adds `dcatap_plus`.

**Guarded**, because a repeat is cheap:
`test_own_generated_shacl_has_no_unexpanded_iris` and
`test_dumped_instance_rdf_has_no_unexpanded_iris` fail on any IRI without a
`scheme://` (`urn:`/`mailto:`/`tel:` aside). They build the graph with
`ShaclGenerator.as_graph()` rather than `serialize()`, so a regression is
*reported* instead of hung on, and `just test` runs them first
(`_test-iris`), before `gen-project` can hang. The test helper and
`gen_merged_shacl.py` use `as_graph()` too — the same triples, minus a text
round-trip and the canonicalisation. The guard was checked against the
pre-fix schema from git: it reports exactly the 11 IRIs above, in under a
second.

**Left alone, on purpose.** The merged snapshot
(`health_dcat_ap_plus.merged.yaml`) still carries six mapping CURIEs — `OBI:` ×2, `IAO:` ×2, `NCIT:`, `epos:` — whose prefixes only
dcat-ap-plus declares. They are annotations (`exact_mappings`/
`close_mappings`) that reach no generated SHACL, OWL, JSON-LD or Python, so
declaring four more prefixes in three places seemed worse than the cosmetic
gap.

**A correction to an earlier diagnosis.** The `subject` entry of
`KNOWN_OWN_SHAPES_VIOLATIONS` had been filed with the DPV/DQV class-membership
group. It isn't one: `is_about_entity` and `is_about_activity` share the
`slot_uri` `dcterms:subject`, so the generated `dcat:Dataset` shape carries
paired property shapes on that one path — `sh:class prov:Entity` and
`sh:class prov:Activity` — and no single value satisfies both. It is the
shared-`slot_uri` sibling of the shared-`class_uri` findings above;
StroemPhi's generalisation of
[linkml/linkml#3931](https://github.com/linkml/linkml/issues/3931) names
`dcterms:subject` as exactly that case. The entry stays in the allowlist; its
comment now says why.

**Upstream, checked the same day.**
[#3931](https://github.com/linkml/linkml/issues/3931),
[#3932](https://github.com/linkml/linkml/issues/3932),
[#3933](https://github.com/linkml/linkml/issues/3933),
[#3574](https://github.com/linkml/linkml/issues/3574), PR
[#3575](https://github.com/linkml/linkml/pull/3575) and PR
[#4116](https://github.com/linkml/linkml/pull/4116) (a fix proposal for
#3933) are all still open, so nothing in 1.12.1 changes the two merged-shape
violations still allowlisted. The three standalone reproductions under
`examples/issues_for_linkml/` were re-run on 1.12.1 and show the same
verdicts; the only differences are the generated Turtle's ordering and
blank-node labels (now RDFC-1.0's `_:c14n0`, …).

### A twelfth finding: "Conflicting URIs" was our own published file, not a LinkML import-depth limit

Until 2026-10-19 this document, `ROADMAP.md` and ResHealth-DCAT-AP's comments
all said the same thing: LinkML's legacy `SchemaLoader` — the one behind
`PythonGenerator`, `gen-yaml`, `gen-project` and `linkml-run-examples`, as
opposed to `SchemaView` — fails with `Conflicting URIs (…) for item: Activity`
once an import chain is two levels deep (ResHealth → this schema →
dcat-ap-plus), so downstream generation needed a local importmap. That was an
inference from the symptom, and it was wrong.

**What was actually being served.** The w3id address
`…/latest/schema/health_dcat_ap_plus.yaml` returned `gen-yaml`'s *merged*
output (the LinkML project template's default for `docs/schema/`): 72
classes — this file's 2, the ported file's 19 and all 51 of dcat-ap-plus's,
copied in — and yet the same `imports:` list as the source. A schema
importing it therefore defined each of those 51 classes twice: once
physically in the file, once through the file's own import of dcat-ap-plus.
The legacy loader's `merge_dicts` (`linkml/utils/mergeutils.py`) accepts a
second definition of a name only if it is structurally identical to the
first, ignoring provenance fields; none of the 51 copies is. `gen-yaml` has
rewritten them: `exact_mappings` added to 49, slot names mangled in 32
(`title` becomes `Activity_title`), `class_uri` changed in 2 and `slot_usage`
in 1. So it raises. `SchemaView` does not complain about such duplicates,
which is why the permalink always passed the canary and only the generators
failed.

**How it was established, not assumed.** A local HTTP server stood in for
w3id, and each variant of the published file was loaded from ResHealth-DCAT-AP
with no importmap through eight generators:

| published file | `SchemaView` | Pydantic, SHACL, OWL, JSON Schema | Python, `gen-yaml`, JSON-LD context |
|---|---|---|---|
| merged output (as it was) | ✓ | ✓ | ✗ `Conflicting URIs … Activity` |
| source, sibling imported by bare name | ✓ | ✓ | ✗ `FileNotFoundError` |
| source, sibling as `./name` | ✓ | ✓ | ✗ on Windows; ✓ with POSIX path handling |
| source, sibling as an absolute URL | ✓ | ✓ | ✓ |

The same error also reproduces with three small schemas and no network:
`gen-yaml` a schema that imports another, then import its output from a third
→ `Conflicting URIs … for item: Thing`.

**Two more quirks of that loader decided how to fix it.** Imports of imports
are processed in the *root* schema's context (`SchemaLoader.resolve` gives
every one of them the root's base directory), so a bare `healthdcat_ap_non_public`
declared in this schema is looked up next to the *downstream* schema and
raises `FileNotFoundError`. And `./name` — the form meant for exactly this —
is rewritten by `resolve_merged_imports` with `pathlib`/`os.path`, which model
file systems, not import names: on Windows it yields `…/latest\schema\name`
and a 404; with POSIX path handling, an `http(s)://` importer's `//` collapses
to `/` and the result is read as a CURIE with prefix `http`. So it only works
for a CURIE-style importer, and only on POSIX. An absolute URL needs neither, so the
published copy imports its sibling as
`https://w3id.org/portail-fresh/Health-DCAT-AP-plus/latest/schema/healthdcat_ap_non_public`
while the source keeps the bare name — local work never goes to the network
for it.

**The fix.** `scripts/publish_schema.py` (run by `just gen-doc`, hence by the
Deploy docs workflow) publishes the source root with that one import
rewritten, the sibling verbatim, and `gen-yaml`'s merged output as
`health_dcat_ap_plus.merged.yaml` under a banner saying not to import it.
w3id has redirect rules only for the two importable files, so the merged
snapshot is reachable on GitHub Pages directly
(`https://portail-fresh.github.io/Health-DCAT-AP-plus/schema/health_dcat_ap_plus.merged.yaml`),
not through the permalink. `tests/test_published_schema.py` publishes into a
scratch folder and imports it from a throwaway downstream schema with the
legacy loader; fed the old merged file instead, the same test fails with the
original `Conflicting URIs … Activity`.

**Result.** Against the real w3id address, on Windows, ResHealth-DCAT-AP
generates through all eight generators with no importmap. Python, Pydantic,
OWL, JSON Schema, the JSON-LD context and the canonical SHACL are identical
to what the importmap route produces (ignoring header lines that carry a date
or a source path); `gen-yaml`'s output differs only in the sibling's entry in
its `imports:` list. On Linux, both repos' CI (Python 3.10–3.14) is green.
ResHealth-DCAT-AP then deleted its importmap (and the scripts that existed
only for it): its generation, its tests — SHACL layers included — and its
docs build all go through w3id now, on Linux as well as Windows, and its
`check_schema_resolves.py` does the legacy-loader generation through the
published schema on every `just test`, so a regression in what is published
shows up there. It still clones this repo in CI, but only for the official
HealthDCAT-AP shapes and vocabulary snapshots its SHACL tests read.

**What is left for LinkML**, none of it blocking and none of it reported yet
(the tracker was searched on 2026-10-19; nothing matched): (a) the two
nested-import quirks above are the legacy-loader twin of what
[linkml/linkml#3499](https://github.com/linkml/linkml/issues/3499) fixed for
`SchemaView` (PR #3855, in 1.12.1), and sit next to the still-open
[#3560](https://github.com/linkml/linkml/issues/3560); (b) `gen-yaml`'s merged
output keeps its `imports:` and so cannot be imported again — and it is what
the project template publishes as `docs/schema/<name>.yaml`, so any
template-based schema imported through its permalink would hit this.

### A thirteenth finding: moving to HealthDCAT-AP release 8 — and three slots that were never on the right predicate

HealthDCAT-AP release 7 now carries a deprecation banner upstream pointing to the
latest version, and release 8 (commit `cd7841f`, 2026-09-18) is the newest
release in the repository, so on 2026-10-21 the port, the tests and the
fixtures moved to it. The previous
two sections' "release 7" statements are left as written: they are the record of
what was true when they were made.

**What release 8 changed for the non-public tier** (diffed file by file against
the release-7 clone, then confirmed against the upstream issue tracker, where
each change has an issue):

| change | effect on this repo |
|---|---|
| shape files exist only in the validator's config tree (`…/ehds/{shapes,recommended,ranges,controlled-vocabularies,…}/`); the flat copies release 7 had in `html/shacl/` are gone | `TIER_FILES` (port script) and `REAL_SHAPE_FILES` (`scripts/gen_merged_shacl.py`) now name sub-folder paths; tests and ResHealth-DCAT-AP take the folder from `gen_merged_shacl.py` instead of spelling it out a third and fourth time |
| `dcatap:` prefix fixed in `range.ttl`, `mdr-vocabularies.shape.ttl`, `deprecateduris.ttl` (issue #45) | the prefix workaround in the port script, the merge script and the tests is gone |
| `Dataset_Shape`'s `sh:property` without `sh:path` (issue #43) | **still there**, one occurrence: the workaround and its "exactly one" assertion stay |
| new `healthdcatap:hdabCoordinator` (0..1, `HealthAgent` shape; `sh:class foaf:Agent` in `range.ttl`, as `geodcatap:custodian` now also has, issue #46) | new slot `hdab_coordinator` on `HealthDataset` |
| CSVW: `csvw:titles` → `csvw:title` (#20), `csvw:name` exactly one (#34), mandatory `dct:title` on the table group, table shape renamed `:CSVWTable_Shape` (#47) | `column_title`, `column_name` (single-valued), `title` on `TableGroup` |
| `dpv:hasPersonalData` values must match `^https://w3id\.org/dpv/dpv-pd#.+` (new `:PersonalDataRestriction`) | a pattern, not a vocabulary: not representable as `values_from`, so the port reports it as skipped; the official shapes inside the merged file enforce it |
| six controlled vocabularies moved from `hdeu-dcat.acceptance.data.health.europa.eu` to `hdeu-dcat.data.health.europa.eu` | every `values_from` of the generated schema, the fixture, the example |
| coding system `ICD-O-3` replaced by `ICD-O` | the fixture's `has_coding_system` |
| new `shapes/graph-guard.ttl` (SPARQL: the graph must contain a `dcat:Dataset`) | **not loaded**, here or in the port: it carries nothing to port and whether the merged shapes should include it belongs with the merge questions |

No property of the non-public tier was removed (the CSVW ones were renamed or
tightened); `non-public-shapes_recommended.ttl` and `imports.ttl` are
byte-identical. The port yields 68 shape-derived facts → 19
classes, 39 new slots and 21 `values_from` bindings.

**Three slots that had been on the wrong predicate since release 7.** The port
finds the slot for a shape's `sh:path` by URI where it can and otherwise by the
snake_case local name — and then reuses any dcat-ap-plus slot of that name
without asking what its URI is. Diffing release 8's output against release 7's
showed `csvw:title` collapsing onto dcat-ap-plus's `title` (`dcterms:title`);
once the port was made to check, two more turned up that release 7 already had:

| shape predicate | silently became | now |
|---|---|---|
| `csvw:title` (release 8; was `csvw:titles`, a new slot) | `dcterms:title` | `column_title` |
| `csvw:name` on `csvw:Column` | `foaf:name` | `column_name` |
| `cv:frequency` on the opening-hours `time:TemporalEntity` | `dcterms:accrualPeriodicity` | `temporal_entity_frequency` |

A CSVW column's name and title, and a contact point's opening-hours frequency,
would therefore have been dumped to RDF on predicates the official shapes
don't ask for. Nothing noticed because no fixture populated either: the
fixture had `has_structured_data: true` but never `has_variables`, and the
official shape for that conditional is the one the pathless-`sh:property`
workaround dropped at the time (it is kept now, see the fifteenth finding). This is the same family as the `cv:contactPoint` /
`contact_point` collision found on 2026-08-21 (`PROPERTY_RENAME`), which had
been handled by hand for that one predicate. Two changes close it for good:
the port script now **raises** when a shape lands on a slot whose URI is not the
shape's own (`predicate_clash`, listing every clash at once, so the next
release's collision stops generation instead of producing a quietly wrong
schema), and the fixture now carries `hdab_coordinator`, a `has_variables`
table group with two columns, and opening hours on the HDAB's contact point, so
HealthDCAT-AP's own shapes check these predicates on every `just test`.
`tests/test_ported_schema.py` additionally pins the three slot URIs without
needing the clone. Checked by mutation, not assumed: pointing `column_name` back
at `foaf:name` in the generated schema makes both official-shapes tests fail
(`MinCount` on `name`, `Node` on `column`), so the fixture does exercise it. (The
wrong URIs of the other two were read off the generated schema, not off a failing
run.)

**A discrepancy in release 8 itself, not reported yet.** The new personal-data
rule and the official example use `https://w3id.org/dpv/dpv-pd#…`
(`dpvpd:Age`). DPV 2.3, fetched on 2026-10-21 from `https://w3id.org/dpv/dpv-pd`,
defines its personal-data categories under `https://w3id.org/dpv/pd#…`
(`pd:Age`, `pd:MedicalHealth`) and nowhere uses `dpv-pd#`. So a real DPV term
fails release 8's own shape, and a conforming one is not a DPV term. The
fixture had used the real `pd:MedicalHealth`; it now follows the official
shapes and example (`dpv-pd#MedicalHealth`, typed `a dpv:PersonalData` in
`tests/data/real_vocabulary_terms.ttl` the way the official example types
`dpvpd:Age`), with the reasoning written next to it. A candidate issue for the
HealthDCAT-AP tracker; filing it is the maintainers' call, not something this
repo did.

**Reading the issue tracker** (https://code.europa.eu/healthdataeu/healthdcat-ap/-/issues,
55 issues on 2026-10-21) also showed how unfinished the target still is, which
is why the clone is now pinned by commit rather than `main`: #51 (the
`healthdcatap:` namespace is a placeholder and will change), #55 / #56 / #4 /
#31 (the CSVW part: a missing `csvw:TableSchema` level, the range of
`csvw:url`, mandatory table name), #37 (`trustedDataHolder` may return), #53
(the activity's `dct:type`, used by shapes and example, is not documented) and
#50 (the shapes import DCAT-AP **3.0.0**, not 3.0.1, which is also the version
dcat-ap-plus's DCAT-AP lineage is based on). ROADMAP.md lists what each would
change here.

**Result.** `KNOWN_OWN_SHAPES_VIOLATIONS` (14), `KNOWN_MERGED_SHAPES_VIOLATIONS`
(2) and `KNOWN_REAL_SHAPES_VIOLATIONS` (empty) are unchanged by the move: the
`HealthDataset` portion of the fixture still conforms to HealthDCAT-AP's own
shape files, now release 8's, including the CSVW, `hdabCoordinator` and
opening-hours constraints it never exercised before. What that statement
covers is exactly what it covered: the five shape files loaded as a set, not
the DCAT-AP 3.0.0 shapes they `owl:import` — the question the 2026-10-21 audit
raised, and the next piece of work.

### A fourteenth finding: the merged shapes left out half of what the official validator checks

An audit on 2026-10-21 (after the release-8 move above) asked what the merged
shapes file actually is. It was a per-class *selection*: our generated shapes
for the classes the five official files target were dropped, the five files
added. Three statements in this repo said that was safe because the official
shapes are "self-sufficient" and "never stacked with plain DCAT-AP's". They are
not, and this section replaces them (the old passages carry a pointer here).

**What the official validator loads** (read from its `config.properties` and the
shape files, release 8, not from the hosted service):

| what | how | where |
|---|---|---|
| the tier's shape files | listed in `validator.shaclFile.<tier>` | `shapes/`, `recommended/`, `ranges/`, `controlled-vocabularies/`, `deprecated/` |
| **DCAT-AP 3.0.0's shapes** | `owl:imports` in `non-public-shapes.ttl`, `non-public-shapes_recommended.ttl` and `range.ttl`, resolved by `owlImportMapping.32/33/35` to local copies | `catalogue/shapes.ttl`, `shapes_recommended.ttl`, `range.ttl` |
| `shapes/graph-guard.ttl` | first in the list; SPARQL: the graph must contain a `dcat:Dataset` | `shapes/` |
| the vocabulary catalogue | `owlImportMapping.0–31,36`, preloaded into the data graph | `catalogue/*.rdf`, `*.ttl` |

The five files are a *delta*: they reuse the IRIs of DCAT-AP's own shapes
(`…/3.0.0/html/shacl/shapes.ttl#Dataset_Shape`, …) and add to them. Left out,
the dataset's `dct:title` and `dct:description`, the `sh:class` checks on
`dct:accessRights`, `dct:language`, `dct:source`, and the shapes for `Agent`,
`Location`, `Identifier`, `CatalogRecord` and `Concept` are all missing: a bare
`<x> a dcat:Dataset` gets 41 results from the five files and 45 with the base
(measured on release 8). The previous merge, and the previous "official shapes"
test, used the five files only, so neither was the official validator, whatever
their names said, and "conforms to HealthDCAT-AP's shapes" meant "conforms to
the part of them that HealthDCAT-AP wrote itself". Nor is the hosted validator
an oracle for either: the audit's author submitted `<x> a dcat:Dataset` to it
and its release-7 type reported 0 errors, 0 warnings (its release-8 type: 17
errors and 33 warnings), so "Sciensano reported no violation" proves nothing
for release 7.

**What the merge is now** (`scripts/gen_merged_shacl.py`, module docstring):

1. the official shapes as the validator assembles them — the five files plus
   every shape file they `owl:import`, resolved through the validator's own
   `owlImportMapping`, refusing to continue when an import has no mapping
   (so a release that imports something new is a loud failure, not a quietly
   weaker file);
2. our generated shapes, **open** (`closed=False`; LinkML closes them by
   default, and a closed shape for a class the official shapes only require as an
   `sh:class` value rejects the official example's `hasBody`, `hasTarget`,
   `label`, `motivatedBy`);
3. minus every NodeShape of ours for a class the official shapes target — now
   including `foaf:Agent`, `skos:Concept` and `skos:ConceptScheme`, which used to
   be listed by hand and are derived since DCAT-AP's shapes are loaded — and for
   the 13 classes of `EXTERNAL_VOCABULARY_STUB_CLASSES`, which are the remaining
   judgment calls (terms authored in external vocabularies, whose real
   language-tagged `dct:title`/`dct:description` fail our `xsd:string` datatype);
4. with four `GENERATOR_WORKAROUNDS` (the fourth was added later, see the
   sixteenth finding) applied to what is left, each of which
   raises when it finds nothing to change (so the day LinkML fixes
   [#3931](https://github.com/linkml/linkml/issues/3931) or
   [#3932](https://github.com/linkml/linkml/issues/3932) it has to be deleted):
   the `sh:path rdf:type` property shapes of `ClassifierMixin` are dropped,
   the `sh:minCount` on `prov:value` of the `prov:Entity` shape is dropped, and
   `prov:Activity`'s `dct:type` accepts `schema:DefinedTerm` **or**
   `skos:Concept` — HealthDCAT-AP types the activity of `prov:wasGeneratedBy`
   with a concept of its health-activity table, in its shapes and its own
   example (documentation of that is open upstream, #53), and dcat-ap-plus
   wants a `DefinedTerm`. That last one widens the class check; it does *not*
   bind the activity to the health-activity table, which the official shapes
   already do; and, the fourth, the `sh:class` constraints that several slots put
   on one predicate (`dcterms:relation`, `prov:used`) become one `sh:or`;
5. plus the official graph. `graph-guard.ttl` is not included: it keeps the
   hosted service from judging non-dataset documents, it is not a constraint on
   dataset metadata, and a shapes graph applied to a fragment would fail it for
   no reason. The vocabulary catalogue is data, supplied by the tests as the
   validator supplies it.

The output is written with deterministic blank-node labels (rdflib's
`to_canonical_graph` does not finish on this graph's 700+ symmetric blank nodes,
so `relabel_blank_nodes` numbers them by where they sit), which means
regenerating an unchanged file is a no-op instead of a 1,500-line diff, and
`test_committed_merged_shacl_is_current` can compare bytes.

**Each ingredient is needed.** Removing one at a time from the final merge and
running the fixture and the official example against it:

| removed | new results |
|---|---|
| the `rdf:type` workaround | `ClassConstraint type` on both |
| the `prov:value` workaround | `MinCount value` on the fixture |
| the `Activity` `dct:type` widening | `ClassConstraint type` on the official example |
| open shapes (closed instead) | `Closed` on `hasBody`, `hasTarget`, `label`, `motivatedBy` for the official example |
| the external-vocabulary exclusion | `Datatype` on `title` and `description` for both |

**What changed in the tests** (`tests/test_shacl_validation.py`). The "real
shapes" test is now the official shapes *with their imports*; HealthDCAT-AP's own
example is run against both the official and the merged shapes and must give the
same three warnings (a country without bounding box or centroid, no `dct:source`)
— the check that our additions never reject what the official validator
accepts; the published `examples/HealthDataset-full-example.ttl` is validated
too; the committed merged file is compared with a fresh build. The data side
follows the official convention: external terms whose shape checks a plain class
are typed inline (they used to be left untyped in the tests and typed only in the
published example, which is why the "26 conflicts" recorded in the passages
above looked like contradictions between two specs: an IRI typed
`dct:RightsStatement` satisfies both the class check and the bare-IRI check,
exactly what the official example does), and the dataset's `dct:source` is a
fully described second dataset, since DCAT-AP's shape wants a `dcat:Dataset`
there. Allowlists: against our own shapes alone 14 → 5 (the other nine were
untyped terms and a bare `dct:source`; the five left are the generator bugs and
the class_uri/slot_uri sharing named in the test file), against the merged
shapes 2 → 0 violations, against the official shapes 0 → 0, with seven warnings
for recommended properties the fixture does not fill.

**Left as it was.** (Corrected the same day, fifteenth finding: the conditional
rule "if `hasStructuredData` is true, `hasVariables` is required" — the one
upstream shape that cannot be loaded as published, #43 — was unenforced here
when this was written, though the official and the hosted validators enforce it;
it is kept as a node shape now.) The vocabulary catalogue given to the tests is the terms the data
references plus one hop of `skos:inScheme`, not the 457,000 triples the
validator preloads. That reduction has cost before: the audit found that the
release-7 official example "failed" with one violation and two warnings in the
reduced environment of the time (no country table) and gave a single warning in
the validator's full one. So the final merge was also run on release 8 against
the full environment (every non-shape file of `owlImportMapping`: 476,528
triples, ten seconds per run; `foaf`'s `index.rdf` does not parse with
rdflib and is skipped): the official example and the fixture give the **same
signatures against the official shapes as against the merged shapes** — the
warnings listed above, plus one violation in both, on a `skos:ConceptScheme`
(`…/authority/atu`) of the validator's own preloaded EU vocabularies that has no
label, i.e. content of the catalogue, not of the data. The reduced catalogue
used by the tests (terms the data references, one `skos:inScheme` hop, and the
country and continent tables) therefore errs on the side of fewer, not other,
results. Not reported upstream yet, and needing an owner's go-ahead: the two
legacy-loader gaps of the twelfth finding and the `dpv-pd#` discrepancy of the
thirteenth.

### A fifteenth finding: the hosted Sciensano validator is a different validator, and how ours compares

The question after the fourteenth: does our merged-shapes check give the same
results as the hosted validator at
https://healthdcat-validator.sciensano.be/shacl/dcat/upload? Answered on
2026-10-21 by submitting ten synthetic documents to its release-8 non-public
type and diffing the reports (with the maintainer's go-ahead: it uploads data to
an external service).

**What the hosted validator is.** Not the official EHDS validator. It is an ITB
instance (TopBraid SHACL on Jena, according to the Test Bed's own guide; it
merges shapes into the input before validating, by default) with its own
configuration: domain `dcat`, types named
`healthdcatap-<tier>.release-<n>-dataset-focus` ("Dataset & distributions"), and
a `dcatap.v3.0.1-dataset-focus` type — read from its public `api/info`. The
official repository's configuration (`…/ehds/config.properties`) has other type
names, and the hosted configuration's shape files are published nowhere I could
find. So "the hosted validator" and "the official one" are two things, and they
differ in ways the probes show.

**Method.** Ten probes (the official example, our published example, a bare
`a dcat:Dataset`, and mutations of the official example: no `dct:title`, the
release-7 vocabulary host, `hasStructuredData` without `hasVariables`, `PUBLIC`
access rights, external terms untyped, personal data in `dpv/pd#`, a literal
activity type), each posted to `POST /shacl/dcat/api/validate` with the type
`healthdcatap-nonpublic.release-8-dataset-focus`, the API's defaults for
`loadImports` and `mergeModelsBeforeValidation`, and `reportSyntax: text/turtle`.
The reports were compared with pyshacl on the official shapes (with their
imports) and on our merged shapes, with the vocabulary terms supplied as the
official validator supplies them. Counts below are `sh:result` entries.

**What agrees.** Rule by rule, nearly everything: what each mutation *adds* to
the unmutated example's result is the same set on both sides for the missing
title (`title` MinCount), `PUBLIC` access rights (`accessRights` Class +
HasValue), personal data in the wrong namespace (`hasPersonalData` Class ×2 +
Node ×2) and a literal activity type (`wasGeneratedBy` Node). For a bare dataset
the 17 violations have identical signatures. The hosted validator also accepts
`dcat:byteSize` typed `xsd:nonNegativeInteger`, as the release-8 specification
and the vendored shapes do.

**What differs, and why.**

| | hosted | ours | cause |
|---|---|---|---|
| HealthDCAT-AP's own example | **12 violations**, 1 warning | 0, 3 warnings | the hosted type loads no vocabulary catalogue: every vocabulary term fails `sh:class skos:Concept` (theme, type, healthCategory, healthTheme, availability ×4, status ×4). The official example is rejected by it. |
| bare dataset, warnings | 33 | 28 | the five extra are `dcat:contactPoint`, `dcat:distribution`, `dcat:keyword`, `dct:spatial`, `dct:temporal`: the recommended constraints that HealthDCAT-AP's own copy of DCAT-AP's `shapes_recommended.ttl` comments out because its dataset shape makes them mandatory. The hosted validator imports DCAT-AP's original files (3.0.1 by the `byteSize` evidence: 3.0.0 says `xsd:decimal`, 3.0.1 `xsd:nonNegativeInteger`; inference, not proof). |
| agent `dct:type` warnings (×8 on our example), `bbox`/`centroid` | none | reported | Apparently "Dataset & distributions" (inferred from the type's label and from these results): the hosted configuration does not apply the agent and location shapes that have their own `sh:targetClass`, only what the dataset and distribution shapes reach. |
| untyped external terms | 16 added | 17 added | same detection, reported at a different level: the hosted engine reports a failed nested `sh:node` once on the dataset's `hdab`/`custodian`/`publisher` (×4), pyshacl reports the inner `frequency` Class result (×8); and our environment types `dct:Standard` terms from the catalogue. |
| literal activity type | 13 | 1 official / 11 merged | our merged shapes add their own `prov:Activity` shape (widened to accept a `skos:Concept`), which also objects to a literal. Pass/fail verdicts agree; counts on already-invalid data do not. |
| `hasStructuredData` true without `hasVariables` | **+1 (`Or`)** | **0** | **a real gap on our side**: the rule sits in a malformed upstream shape (#43) that pyshacl cannot load, and the loader dropped it. |

**The gap is closed.** `load_official_shapes_graph()` now keeps that shape as a
node shape of its own with the target of the shape that held it (it keeps its
own message and severity) instead of dropping it. The same probe now gives one
`Or` violation on both the official and the merged shapes, the unmutated example
none, and `test_structured_data_without_variables_is_a_violation` pins it.

**What this does not settle.** The hosted type's own result for valid data is
not a standard to match: it rejects the official example, because of its
environment rather than its rules (the UI offers no way to load the vocabularies;
whether Sciensano's production setup differs from the API's defaults I could not
see). So the comparison of record is rule by rule, as above. The official
engine on the official configuration has not been run: that needs the ITB
validator image (Docker), not downloaded here. Worth telling Sciensano: their
release-8 type reports 12 errors on HealthDCAT-AP's own example. Not done: that
is theirs to hear, not ours to file.

### A sixteenth finding: no attribute node and no used entity could validate on an Activity

Found on 2026-11-27 while writing the next classes of ResHealth-DCAT-AP (a group
of participants and an outcome, both entity-side, to hang on a study). Hand-built
nodes on the fixture's data generating activity, against the merged shapes:

| node on the activity | result before |
|---|---|
| `dcterms:relation` to a `prov:Entity` (a qualitative attribute) | `ClassConstraint relation` |
| `dcterms:relation` to a `qudt:Quantity` (a quantitative attribute) | the class check passes, then the quantity shape's own results |
| `prov:used` to an entity (IRI) | `ClassConstraint used` |
| `prov:generated` to an entity | conforms |

**Cause.** dcat-ap-plus reuses one predicate URI for slots with different ranges
(a sibling of the `dcterms:relation` collision of the fourth and fifth
port bugs, and of linkml/linkml#3932): `dcterms:relation` is `has_qualitative_attribute`
(`QualitativeAttribute`, `prov:Entity`) **and** `has_quantitative_attribute`
(`QuantitativeAttribute`, `qudt:Quantity`); `prov:used` is `had_input_entity` and
`evaluated_entity` (`prov:Entity`) **and** `realized_plan` (`prov:Plan`, single
valued). LinkML emits one property shape per slot, and a value must satisfy all of
them: a `dcterms:relation` value had to be a `prov:Entity` *and* a `qudt:Quantity`,
a `prov:used` value a `prov:Entity` *and* a `prov:Plan`, and `realized_plan`'s
`maxCount 1` capped the whole path, entities included. Exactly five (node shape,
path) pairs are affected, found by listing every path with property shapes of
different `sh:class` in the generated shapes: `dcterms:relation` on `prov:Activity`,
`prov:Agent`, `prov:Entity` and `prov:SoftwareAgent`, and `prov:used` on
`prov:Activity`. Neither the fixture nor the official example puts a value on
either predicate (it would have failed), which is why nothing showed it. It also means the attribute pattern (attributes through
`has_qualitative_attribute`) could not validate anywhere on the Activity side.

**The fix, the fourth workaround** (`merge_conflicting_class_constraints`): per
node shape and path with property shapes of different `sh:class`, they become one
property shape with `sh:or` over the classes. Each option keeps its own
`sh:nodeKind` (a used entity must be an IRI, a plan may be a blank node), and a
cardinality that belonged to one slot becomes a qualified count on that class
(`realized_plan`: `sh:qualifiedValueShape [ sh:class prov:Plan ]` with
`sh:qualifiedMaxCount 1`: at most one plan, any number of entities). It raises on
any constraint it cannot combine and, like the others, when it finds nothing to
change. The merged shape carries a neutral description instead of one slot's.
Checked structurally against the previous file (blank-node labels ignored): 4
node shapes of 114 differ, exactly those five property shapes and the one
qualified count.

**Result.** Qualitative and quantitative attributes, used entities, one plan and
several entities all conform; a `dcterms:relation` or `prov:used` value of neither
kind, an entity as a blank node and two plans each add exactly one result
(`Or relation`, `Or used`, `QualifiedMaxCount used`). `tests/test_shacl_validation.py`:
three unit tests of the rewrite on tiny graphs and ten cases on the fixture.

**Not done.** Our own generated shapes alone still carry the conflicts (the merge
repairs a copy); the upstream cause is dcat-ap-plus's shared `slot_uri`s, to be
raised there.

### A seventeenth finding: a title in two languages was refused everywhere outside the dataset

Found on 2026-12-11 while writing a prototype French catalogue of studies and
datasets from a profile built on this schema: every French or English text on a
study or activity failed. LinkML has no type for language-tagged text, so
`range: string` became `sh:datatype xsd:string`, which `"Suivi"@fr` (an
`rdf:langString`) is not; and the single-valued `title` and `description` of 16
node shapes (`prov:Entity`, `prov:Plan`, ...) also capped a text at one value, so
two languages could not be written there at all. Datasets were never affected:
their shapes are the official ones, which ask only for a literal.

**The fix, the fifth workaround** (`accept_language_tagged_text`): on our own
shapes, `dct:title`, `dct:description` and `dcat:keyword` accept `xsd:string` or
`rdf:langString` (`sh:or`), and `sh:maxCount 1` becomes `sh:uniqueLang true` plus
"at most one value without a tag" (`sh:qualifiedMaxCount 1` on `xsd:string`): one
title per language, one untagged title at most. Checked structurally against the
previous file (line endings normalised): 17 node shapes of 108 differ, on
`dct:title` and `dct:description` only. `tests/test_shacl_validation.py`: six
cases on the fixture (two in one language, two untagged and a number still fail)
and two unit tests.

**Not done.** `prov:value` (attribute values) stays a plain string. Only the merged
shapes changed: the Python classes, the JSON Schema and the plain generated SHACL
still hold one untagged string where a slot is single-valued, so bilingual data is
written as RDF, not through them. The deeper fix would be a language-tagged text
type in LinkML.
