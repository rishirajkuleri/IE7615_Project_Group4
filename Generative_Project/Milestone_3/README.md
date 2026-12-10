# Milestone 3 — Image Generation and Quantitative Evaluation

IE 7615 Neural Networks and Deep Learning — Group 4

## Objective
Evaluate text-to-image quality across Stable Diffusion model versions and classifier-free guidance configurations, combining generated examples with quantitative and qualitative assessment. This builds on the Milestone 2 parameter sweeps.

## Experiment configurations
| Label | Model | Guidance scale |
| --- | --- | ---: |
| `sd15_g3` | Stable Diffusion 1.5 | 3.0 |
| `sd15_g7.5` | Stable Diffusion 1.5 | 7.5 |
| `sd15_g12` | Stable Diffusion 1.5 | 12.0 |
| `sd21_g7.5` | Stable Diffusion 2.1 | 7.5 |

## Repository layout
- `Notebooks/` — one generation notebook per configuration, the evaluation notebook, and the combined evaluation notebook. Existing ` (1)` filename suffixes are retained to avoid duplicate notebooks.
- `Evaluation/` — metrics CSVs, charts, and archived evaluation outputs from all four configurations.
- `Evaluation/combined_eval.zip` — combined evaluation package.
- `Evaluation/sd15_g3_eval.zip`, `sd15_g7.5_eval.zip`, `sd15_g12_eval.zip`, `sd21_g7.5_eval.zip` — per-configuration evaluation packages.
- `data/prompts_eval.csv` and `data/prompts_test.csv` — input prompt sets synced from project Drive.

## Reproduce
1. In a GPU-enabled Google Colab runtime, run the generation notebook for each configuration in `Notebooks/`.
2. Set workspace input/output paths to your own folders; the original project uses Google Drive.
3. Use the same evaluation prompt set for comparable model/settings runs.
4. Run the evaluation and combined-evaluation notebooks and inspect `Evaluation/*.csv`, `Evaluation/*.png`, and archived artifacts.
5. Consider FID and Inception Score alongside direct visual prompt adherence, blank-image rates, and consistency. No single metric guarantees semantic correctness.

## Interpreting results
The committed `milestone3_metrics.csv` records `sd15_g3` with **499 images, 1 black image excluded, FID 94.71, and Inception Score 16.52 ± 1.76**. See the CSV and other evaluation files for the measured results; do not infer missing configuration scores from this one row.

## Output archive vs Drive
Original Drive paths include `outputs/milestone3/generated/` and `outputs/milestone3/evaluation/`, with four configuration-specific subfolders and a combined evaluation folder. GitHub stores notebooks, charts, metrics, and ZIP archives, but individual generated/evaluation images are **not verified as individually mirrored**. The source output tree remains in the [shared Drive](https://drive.google.com/drive/folders/1OWZNp0JQjZ6Hz4OqREzrCs7lntTIkgDx?usp=drive_link).

Milestone 4 uses the findings to select evaluated demonstration settings; it should not be interpreted as training a new diffusion model.
