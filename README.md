# TestData.Base

Synthetic, statistically plausible **universal population data** — Persons, Personas, and the profiles that describe them. Knows nothing of education-as-a-system.

> **Status**: bootstrap scaffold. One hand-authored anchor Persona + all profile kinds + one Relationship group. ReferenceData skeletons stubbed. Generator script not yet implemented.
>
> **Authoritative architecture**: `DOCUMENTATION/04.Architecture/03.Patterns/TestData/ARCHITECTURE-TESTDATA.md`
> **Authoritative implementation**: `DOCUMENTATION/06.Development/TestData/IMPLEMENTATION-TESTDATA.md`
> **Governing decision**: ADR-017-TESTDATA-SYNTHETIC-POPULATION

## Hard rules

- **Dev / test / demo non-production only.** Never seeded into prod.
- **No real persons.** All entries are synthetic. Names drawn from curated culture-partitioned pools.
- **YAML only.** No JSON. No SQL. No CSV.
- **Aliases, never GUIDs, in cross-references.** Persons are identified by human-memorable slugs (`cat-hat-roof`). Personas are `{alias}.P{n}`.
- **Cross-references target Personas, not Persons.** Relationships are between personas of a person, not between persons.
- **No national assumptions.** This repo is Tier 1 (international). Nothing NZ-specific, nothing US-specific, nothing UK-specific. National flavour lives in Tier 2 overlays (`TestData.Aotearoa`, future siblings). If a concept does not exist in every country, it does not live here. See `ARCHITECTURE-TESTDATA.md` §13.
- **Synthetic-ness must be self-evident.** Anchor slugs use a reserved synthetic prefix; display titles carry a synthetic marker where the title could plausibly read as a real place or organisation. See `ARCHITECTURE-TESTDATA.md` §14.

> **Known debt:** today's `RF_Ethnicities`, `RF_Names/Names.Maori.yml`, and any `nz-*` Places violate the Tier 1 rule. They will move to `TestData.Aotearoa` when the tier split is executed (before the loader LM is built).

## Layout

```
ReferenceData/        # distributions, ratios, biological/logical constraints
Persons/              # one file per Person (the biological/biographical record)
Personas/             # one file per Persona ({alias}.P{n})
Profiles/             # Demographics, Social, Health, SocialAssistance, Education, Military, Job
Relationships/        # families, whānau, friend-circles, household-shares
_Generator/           # deterministic, re-runnable batch generator (future)
```

## Adding an entry by hand

1. Pick an unused alias from `ReferenceData/RF_AliasPool.yml`.
2. Create `Persons/{alias}.yml` with title + description + biographical anchors.
3. Create one or more `Personas/{alias}.P{n}.yml` describing the person at distinct life stages.
4. Create the declared profile files under `Profiles/*/{alias}.P{n}.yml`.
5. Optionally include the Persona in one or more `Relationships/*.yml` groups.

Every YAML file begins with a `title:` and `description:` so the entry self-documents the test scenarios it surfaces.
