# Fine-Grained Recognition with Vision-Language Models

**Research question:** Can vision-language models achieve better
fine-grained image classification than conventional classifiers when
only a few labeled examples are available?

I compare a conventional CNN, CLIP zero-shot, CLIP with improved text
prompts, and CLIP adapted with a few labeled examples (1, 5 and 10 per
class) on CUB-200-2011 and Stanford Cars.

## Status
- [x] CUB-200 CLIP features cached (ViT-B/32)
- [x] CLIP zero-shot baseline (CUB)
- [x] Few-shot linear probe, 1/5/10 shots (CUB)
- [ ] Stanford Cars
- [ ] CNN baseline (timm ResNet-50)
- [ ] Prompt study
- [ ] Demo app
- [ ] Paper

## Results: CUB-200-2011 (official train/test split)

| Method                  | Top-1 (%)  | Top-5 (%) |
|-------------------------|------------|-----------|
| CLIP zero-shot          | 52.9       | n/a yet   |
| Linear probe, 1-shot    | 28.0 ± 0.4 | 57.6      |
| Linear probe, 5-shot    | 54.4 ± 0.6 | 84.7      |
| Linear probe, 10-shot   | 63.9 ± 0.1 | 90.2      |

Mean ± std over 3 random few-shot splits (seeds 0-2). Frozen CLIP
ViT-B/32 image features, logistic regression with C=10 (not yet tuned).

**Observation:** at 1 shot the linear probe (28.0%) is far below CLIP
zero-shot (52.9%). The probe overtakes zero-shot at about 5 shots per
class.

## Repository structure
- `notebooks/`: experiments (`01_cub_features.ipynb`)
- `src/`: reusable code (coming)
- `results/`: tables and plots (coming)
- `app/`: demo (coming)

## Data
CUB-200-2011: https://www.vision.caltech.edu/datasets/cub_200_2011/
(non-commercial research and educational use only). Data and cached
features are not stored in this repo.
Regularisation C was checked on a held-out validation split
(C in {10, 100, 1000}); validation accuracy changed by under
2 points, so C=10 is used throughout.

logistic regression with C=10 (checked on a held-out validation split; accuracy changed by under 2 points across C = 10, 100, 1000).
