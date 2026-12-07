# Changelog

History of `InSilico:VegaModels-All`, the artifact that records which set of models goes together: it carries no
code, only the Core version and one dependency per model module. The history starts with 1.4.2; the earlier
releases are recorded only by their tags.

## 1.4.2 - 2026-12-07

**The set to use with CDK 2.14.1.** This is the point of this release: the Core moves from 2.3 to 2.14.1, and
this artifact pins the models that go with it.

**Predictions change.** Measured by running every model over its own training set, 108 modules give identical
results and 13 differ, each on a single molecule (three for two of them). The causes are three and all of them
are understood:

- **rings holding phosphorus (P-N and P-O) are now aromatic**, because `ElectronDonation.cdk()` no longer
  excludes a ring phosphorus by element. Six molecules across the training sets, in eight modules;
- **a few rings holding N-O-N or N-N** are perceived as aromatic, by the same mechanism. Five molecules, in four
  modules;
- **the XLogP of N-acylated amino acids** was corrected by CDK, which changes the Verhaar class of cephalexin.

One further difference, on TotalHLQsarins, is not caused by CDK: it is the known non-reproducibility of PaDEL on
molecule 1068 of its training set.

The serialized training sets `ts_*.dat` of the models still hold similarity descriptors and predictions computed
with CDK 2.3. They are not realigned here: where the perception of a molecule changed, that molecule's entry is
stale, which affects the applicability domain and not the prediction.

- **InSilico Core 1.4.2** in place of 1.4.1.
- **VegaModels-VerhaarToxtree 1.1.1** and **VegaModels-CramerToxTree 1.1.1**, both on ToxTreeRules 1.0.1, built
  on the same CDK.
- **VegaModels-SkinSensitizationToxTree 1.0.2**, which no longer pins beam-core 1.3.3.
- Every other model module keeps the version it had in 1.4.1: none of them needed a change of its own, since the
  Core is a separate artifact and the model jars do not carry it.
