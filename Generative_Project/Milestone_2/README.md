# Milestone 2 — Stable Diffusion Parameter Sweeps

IE 7615 Neural Networks and Deep Learning — Group 4

## Objective
Investigate how inference-time parameters affect text-to-image generation using Stable Diffusion v1.5. We examine classifier-free guidance scale and sampling schedule/step count on a fixed prompt set, retain qualitative outputs, and record experiment logs.

## Contents
- `Milestone_2_guidance_sweep.ipynb` — original Google Colab guidance-sweep notebook synced from the project Drive.
- `Milestone2_Summary_doc.pdf` — submitted milestone summary.
- `guidance_sweep_log.csv` — recorded guidance sweep.
- `schedule_sweep_log (1).csv` — recorded scheduler/step sweep.
- `milestone2.zip` — archived outputs supplied with the existing repository (not a claim that all Drive images are included).
- `data/prompts_sweep.csv` — sweep prompts.
- `data/prompts_test.csv` — test prompts.
- `data/prompts_eval.csv` — evaluation prompts, reused in later milestones.

## Experiment design
The guidance sweep compares CFG guidance scales **1, 3, 5, 7.5, 10, and 15**. The schedule sweep compares **PNDM, DDIM, DPMSolver++, and Euler Ancestral** samplers with **20, 30, and 50** denoising steps. Sample image filenames incorporate prompt identifiers, guidance settings, scheduler names, and step counts. The test/sweep CSVs and logs are the authoritative records of experiment rows.

## Reproduction
1. Open `Milestone_2_guidance_sweep.ipynb` in Google Colab and enable a GPU runtime.
2. Install the notebook's dependencies, including PyTorch, Diffusers, Transformers, and Accelerate.
3. Change any Google Drive path constants to match your own workspace. The original notebook references a project folder under `/content/drive/MyDrive/`.
4. Point the notebook at the prompt CSVs and run cells in order.
5. Compare generated images to the experiment logs. Stochastic image generation and hardware/library versions can affect exact pixel results.

## Output locations and completeness
The shared project Drive uses `outputs/milestone2/baseline/`, `outputs/milestone2/guidance_sweep/`, and `outputs/milestone2/schedule_sweep/`. The original Drive listing contained **20 baseline images, 125 guidance-sweep items, and 66 schedule-sweep items**. These are **not individually mirrored here**; the existing `milestone2.zip` must not be assumed to contain every image. See [shared project Drive](https://drive.google.com/drive/folders/1OWZNp0JQjZ6Hz4OqREzrCs7lntTIkgDx?usp=drive_link) for the original output hierarchy.

## Notes
- This milestone is an experimental comparison, not model fine-tuning.
- Two very small PNGs in the original Drive baseline and several 842-byte guidance images may represent failed/blank generations; inspect before interpreting results.
- Milestone 3 extends the work with systematic evaluation and model/configuration comparisons.
