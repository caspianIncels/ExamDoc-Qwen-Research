# Evidence and reproducibility guide

## Reading order

1. Read the repository README.
2. Open the main notebook.
3. Inspect the CSV tables linked below.
4. Review the original archived figures in the figures directory.

All tables are archived measurements or recorded descriptive results. The main notebook recomputes paired tests, Holm adjustments, rank correlations and qualitative summaries where individual observations are present.

## Table inventory

| CSV | Rows | Provenance |
|---|---:|---|
| [measurements.csv](../results/measurements.csv) | 689 | ExamDoc_Evidence.zip :: measurements.csv |
| [paired_original.csv](../results/paired_original.csv) | 6 | ExamDoc_Evidence.zip :: results/paired_tests.csv |
| [correlation_original.csv](../results/correlation_original.csv) | 5 | ExamDoc_Evidence.zip :: results/correlations.csv |
| [state_original.csv](../results/state_original.csv) | 185 | ExamDoc_Evidence.zip :: results/states.csv |
| [directions.csv](../results/directions.csv) | 3 | ExamDoc_Evidence.zip :: results/directions.csv |
| [manual_counts.csv](../results/manual_counts.csv) | 12 | ExamDoc_Evidence.zip :: results/manual_counts.csv |
| [manual_pairs.csv](../results/manual_pairs.csv) | 8 | ExamDoc_Evidence.zip :: results/manual_pairs.csv |
| [omitted.csv](../results/omitted.csv) | 6 | ExamDoc_Evidence.zip :: results/omitted.csv |
| [photo_differences.csv](../results/photo_differences.csv) | 419 | ExamDoc_Evidence.zip :: results/photo_differences.csv |
| [model_audit.csv](../results/model_audit.csv) | 30 | ExamDoc_Evidence.zip :: results/pilots.csv |
| [image_specific_records.csv](../results/image_specific_records.csv) | 652 | ExamDoc_FGSM_Analysis.zip :: fgsm_semantic_similarity.csv |
| [universal_records.csv](../results/universal_records.csv) | 300 | ExamDoc_FGSM_Analysis.zip :: universal_comparison_details.csv |
| [image_quality_summary.csv](../results/image_quality_summary.csv) | 4 | ExamDoc_FGSM_Analysis.zip :: fgsm_quality_summary.csv |
| [semantic_summary.csv](../results/semantic_summary.csv) | 4 | ExamDoc_FGSM_Analysis.zip :: fgsm_semantic_similarity_summary.csv |
| [layer_summary.csv](../results/layer_summary.csv) | 37 | ExamDoc_FGSM_Analysis.zip :: fgsm_layer_summary.csv |
| [fgsm_older_tests.csv](../results/fgsm_older_tests.csv) | 4 | ExamDoc_FGSM_Analysis.zip :: fgsm_statistical_tests.csv |
| [complete_feature_scan.csv](../results/complete_feature_scan.csv) | 376 | ExamDoc_feature_analysis_results.zip :: feature_results.csv |
| [feature_stats.csv](../results/feature_stats.csv) | 16 | ExamDoc_feature_analysis_results.zip :: feature_statistics.csv |
| [same_token_stats.csv](../results/same_token_stats.csv) | 14 | ExamDoc_feature_analysis_results.zip :: same_token_statistics.csv |
| [image_dimensions.csv](../results/image_dimensions.csv) | 188 | ExamDoc_feature_analysis_results.zip :: image_features.csv |
| [baseline_states.csv](../results/baseline_states.csv) | 444 | ExamDoc_FINAL_ANALYSIS (1).zip :: baseline_hidden_states.csv |
| [visual_token_pilot.csv](../results/visual_token_pilot.csv) | 8 | ExamDoc_FINAL_ANALYSIS (1).zip :: visual_token_analysis.csv |
| [pilot_layer_drift.csv](../results/pilot_layer_drift.csv) | 111 | ExamDoc_FINAL_ANALYSIS (1).zip :: perturbation_layer_drift.csv |
| [qualitative_audit.csv](../results/qualitative_audit.csv) | 30 | ExamDoc_completed.csv (categorical audit fields only) |
| [model_metrics.csv](../results/model_metrics.csv) | 2 | Untitled16.ipynb and lora.ipynb (recorded output tables) |
| [lora_loss.csv](../results/lora_loss.csv) | 16 | lora.ipynb (recorded 16-step training log) |

## Interpretation of the core fields

- `image_id`: an internal photograph identifier; no original image is included.
- `condition`: the recorded experimental or control condition.
- `mean_drift`: mean cosine distance over the visual representation states.
- `semantic_distance`: one minus sentence-embedding cosine similarity.
- `ssim`, `psnr`: archived visual distortion metrics.
- `state_0` through `state_36`: scalar representation-drift measurements, not hidden vectors or model weights.
- `p_raw`: unadjusted p-value; `p_holm6`, `p_holm5`, and `p_holm185` identify different multiple-comparison families.
- `direct_changed`, `lora_changed`: whether the generated description changed, not whether it became factually wrong.
- `overall_result`: AI-assisted qualitative classification. Independent human validation is still required.

## Scope

This package reproduces analysis of archived evidence. It does not regenerate manipulated inputs, modify model parameters, retrain models, include actual exam photos, or provide arbitrary original procedures as a runnable pipeline. Original project artifacts are retained separately for controlled review. The 25-run preliminary design is documented; the complete original 25-row export was not identified.

The included exploratory feature-scan results are separate from the main paired study. Avoid treating them as additional independent trial samples.
