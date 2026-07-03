# ReferenceData

Distributions, ratios, and constraints that drive the generator.

- `RF_AliasPool.yml` — curated slug-triplet pool used to mint new Person aliases.
- `RF_Ethnicities.yml` — ethnicity distribution (OECD/WHO primary; regional overlays additive).
- `RF_Cultures.yml`, `RF_Languages.yml` — cultural axes; partitioned name pools live under `RF_Names/`.
- `RF_Illnesses.yml`, `RF_Impairments.yml` — health-condition prevalence with biological constraints.
- `RF_Occupations.yml`, `RF_HouseholdForms.yml`, `RF_SocialAssistanceKinds.yml` — social/economic distributions.
- `RF_Names/Names.{Culture}.yml` — culture-partitioned given/family name pools.

See `DOCUMENTATION/04.Architecture/03.Patterns/TestData/ARCHITECTURE-TESTDATA.md` §5.
