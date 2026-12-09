# Milestone 4 — Final Combined Evaluation

**From Words to Worlds: Text-to-Image Generation Using Transformer and Diffusion Models**  
IE 7615 — Deep Learning for AI  
Rishi Raj Kuleri · Giastina Morano · Sujita Godishala

## Contents
- [Runnable notebook](Notebooks/Milestone_4_Final_Evaluation.ipynb): final evaluation code without saved outputs.
- [Executed notebook](Notebooks/Milestone_4_Final_Evaluation_Executed.ipynb): saved execution counts, logs, numerical outputs and tables. The four inline PNGs are stored separately in Figures.
- [Evaluation tables](Evaluation/Tables/): summary CSVs transcribed from displayed notebook results, rounded to displayed precision rather than original full-precision Colab exports.
- [Figures](Evaluation/Figures/): PNGs extracted directly from the executed notebook's displayed figures, not necessarily the resolution of the original Colab file exports.
- [Milestone 3](../Milestone_3/): prior generation notebooks and evaluation archives.

## Evaluation protocol
The final evaluation reuses 2,000 generated images (500 per setting), 4,948 reference images and the same 500 evaluation prompts. It excludes only completely black images (every RGB channel value equals zero), consistently across all settings. It evaluates FID (lower is better), Inception Score (higher is better), CLIP cosine similarity (higher is better) and paired CLIP tests with Bonferroni correction. No diffusion inference or training is rerun.

| Setting | Evaluated | Excluded | FID | IS | CLIP |
|---|---:|---:|---:|---:|---:|
| SD 1.5, g=3 | 499 | 1 | 94.714989 | 16.256239 | 0.304659 |
| SD 1.5, g=7.5 | 495 | 5 | 86.755035 | 17.473642 | 0.312461 |
| SD 1.5, g=12 | 495 | 5 | 86.661270 | 16.266590 | 0.312069 |
| SD 2.1, g=7.5 | 500 | 0 | 87.199921 | 16.552298 | 0.313475 |

11 images were excluded, leaving 1,989 evaluated images and 491 prompts valid across all settings. SD 1.5 at guidance 12 has the lowest observed FID; SD 1.5 at guidance 7.5 has the highest observed IS; SD 2.1 at guidance 7.5 has the highest observed CLIP similarity. These results do not prove overall model superiority.

## Reproduction
Open the runnable notebook in Google Colab with a GPU, mount Google Drive and select the complete shared project directory. The notebook expects the original COCO reference images, evaluation prompts, Milestone 3 generated PNGs and generation logs. Existing repository archives may not contain the entire generated image set. Run all cells sequentially. The notebook writes new files to `outputs/milestone4/evaluation/` without modifying Milestone 3 outputs.

## Remaining original deliverables
The original full-precision CSV/JSON exports, per-image audit, per-image CLIP scores, prompt-ID JSON files and evaluation configuration were reported as saved in Google Drive by the executed notebook, but their actual exported bytes were unavailable during upload. Run the notebook or copy the original files from that output directory to preserve them. The final report, slides and demo are not included because verified final copies were unavailable. No placeholder results have been fabricated.
