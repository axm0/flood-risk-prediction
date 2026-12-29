# Flood risk in Baltimore County

This notebook study combines Maryland property assessments with geospatial
flood data to estimate potential loss for individual properties. The
[presentation](Flood%20Risk%20Prediction.pptx) summarizes the analysis.

![Flood risk analysis](images/Screenshot%202025-05-16%20192058.png)

## Follow the analysis

1. [Prepare property assessments](bmc_property_assessments_final.ipynb).
2. [Join properties to flood data](BMC_Dataset_merged_with_FPD_nearest_geom_and_flood_probability.ipynb).
3. [Explore model improvements](Model_Enhancement.ipynb).
4. [Estimate expected losses](expected_loss.ipynb).

The repository includes the notebooks and presentation. Reproducing the
analysis requires the original datasets and local paths referenced in the
notebooks. See the [methods and environment notes](REPORT.md) for details.
