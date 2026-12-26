# Manual corrections (overrides)

The sheets in `metadata/` are the metadata as the submitters gave them. Corrections that the ReDU team makes
are kept here instead, one file per dataset, for datasets of any repository (MassIVE/GNPS, MetaboLights,
Metabolomics Workbench, NORMAN, ...). The ReDU workflow fetches this folder with the sheets on every run and
applies the corrections to the merged table, after all repositories are read and before the final rules.
So a submitter's sheet only needs to change when its own content is certainly wrong.

## File format

`overrides/<dataset>.tsv`: the dataset as in ReDU's `ATTRIBUTE_DatasetAccession` (`MSV000083889.tsv`,
`MTBLS14508.tsv`, `ST002292.tsv`, `NORMAN-378d117b-32b6-5563-a7cd-6775a7f9f065.tsv`). Tab-separated, a header
line, then one correction per line. Lines starting with `#` are comments.

| column | |
|---|---|
| `filename` | The file(s) to correct: a file name (`Holl_1.mzML`, every copy of that file in the dataset), a path in the dataset (`ccms_peak/raw/Holl_1.mzML`), or a pattern of either with `*`, `?`, `[...]` (`*_Holl_DOM_*`). `*` alone: every file of the dataset. |
| `where` | Optional: only the files whose other columns have these values, e.g. `LatitudeandLongitude=0.3994\|-50.4888` (several conditions joined by ` && `). |
| `column` | The ReDU column to set, e.g. `ENVOEnvironmentMaterial`, `SampleTypeSub1`, `LatitudeandLongitude`, `Country`. |
| `old_value` | Optional but recommended: the value the file has now. The correction only applies while the file still has it; once the source changes, the run's report lists the line as stale, so it can be checked and removed. |
| `new_value` | The new value. `missing value` clears the field. |
| `reason` | Required: the evidence, and who made the correction when. |

Rules:
- Values must be allowed values of the column (the terms of its vocabulary or ontology); coordinates are
  `latitude|longitude` in decimal degrees.
- An ontology term (ENVO, UBERON, DOID, HPO) also sets its Index column; `NCBITaxonomy` also sets
  `NCBIRank` and `NCBIDivision` (the lineage follows in the workflow).
- `Exposure` takes an ECTO / PECO term and also sets `ExposureIndex` and `OrganismExposureAgent` /
  `OrganismExposureAgentIndex`; `FoodOntologyTerm` takes a GFOP term and also sets `FoodOntologyIndex`.
- `SubjectIdentifierAsRecorded` also sets `UniqueSubjectID` (`<dataset>_<subject>`); `AgeInYears` also sets
  `LifeStage` on human rows. `AgeInYears`, `BodyMassIndex` and `TimePointHoursRelativeToEvent` take numbers.
- Not allowed: the columns that identify the file (`filename`, `USI`, the dataset, `DataSource`) and the columns
  set from others (Index columns, NCBI lineage, `UniqueSubjectID`, the exposure agent). `CellLine` is not
  supported yet.
- Lines apply in order; a later line wins for the same file and column.

## What a run did

Each run writes `overrides_report.tsv` next to the ReDU table: per line, the files it matched, changed, and
already found right, or why it was not applied (invalid value, no matching file, dataset not in ReDU, stale).
`overrides_used.tsv` keeps all lines of the run; the next run uses it if it cannot fetch this repository.

## Example

```
filename	where	column	old_value	new_value	reason
*_LW_*		ENVOEnvironmentMaterial	sea water	lake water	Location 'Lake Washington' (the study's own sample factor) at 47.633,-122.3 (2026-12-05)
*	LatitudeandLongitude=45.13869|29.16975	ENVOEnvironmentBiome	marine biome	large river delta biome	Station inside the Danube Delta (2026-12-05)
sed_13_neg.mzML		LatitudeandLongitude	0321.557|6011.162	-3.35928|-60.18603	Degrees and decimal minutes; same as sed_13_pos.mzML (2026-12-05)
```
