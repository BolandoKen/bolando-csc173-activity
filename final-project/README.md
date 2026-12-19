# Adaptive Wardrobe Recommendation Using Vision Transformers
**CSC173 Intelligent Systems Final Project**  
*Mindanao State University – Iligan Institute of Technology*  
**Student:** Jan Atkinson Bolando, 2023-1864  
**Semester:** AY 2026–2027, Semester 1  

[![Python](https://img.shields.io/badge/Python-3.14-blue)](https://www.python.org/) [![PyTorch](https://img.shields.io/badge/PyTorch-ML-orange)](https://pytorch.org/) [![Next.js](https://img.shields.io/badge/Next.js-Frontend-black)](https://nextjs.org/) [![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)](https://fastapi.tiangolo.com/)

## Abstract

Choosing compatible outfits from an existing wardrobe can be difficult, particularly when the user has limited styling experience or wants to discover new combinations. Wearable is a computer vision application that recognizes individual garments, ranks outfits using their visual features, and adapts recommendations to user feedback without retraining the vision model. The system uses a frozen Vision Transformer (ViT-B/16) to extract normalized 768-dimensional embeddings from the Polyvore Outfits dataset. After item-ID and image-hash leakage checks, the final compatibility evaluation used 30,282 test samples, while garment classification used 70,033 test items across 11 categories. A lightweight multilayer perceptron achieved 93.07% classification accuracy and 89.63% macro-F1. A Deep Sets-style compatibility model obtained 80.03% ROC-AUC, and a dedicated ranking model achieved 46.19% fill-in-the-blank accuracy compared with a 25% random-choice baseline. A feedback-based preference profile reranked 12 of 18 outfits in a controlled wardrobe experiment. The trained models were integrated into a responsive Next.js application with a FastAPI backend, SQLite persistence, and local image storage. Results demonstrate a functional wardrobe-based recommendation pipeline and measurable adaptation, although the proposed 50% completion accuracy target was not reached and real user satisfaction has not been evaluated.

## Table of Contents

- [Final Project Presentation](#final-project-presentation)
- [Introduction](#introduction)
- [Related Work](#related-work)
- [Methodology](#methodology)
- [Experiments & Results](#experiments--results)
- [Discussion](#discussion)
- [Ethical Considerations](#ethical-considerations)
- [Conclusion](#conclusion)
- [Installation](#installation)
- [References](#references)
- [Github Pages](#github-pages)

## Final Project Presentation

[![Watch the Final Project Presentation](https://img.youtube.com/vi/PncNsrZ0VK8/maxresdefault.jpg)](https://youtu.be/PncNsrZ0VK8)

[Watch the full presentation on YouTube](https://youtu.be/PncNsrZ0VK8)

*Note: The presentation video was completed within the original submission deadline. The video link was added to this repository afterward.*

**Presentation completed:** December 17, 2026  
**Repository link added:** December 19, 2026

## Introduction

### Problem Statement

Users may own several garments but struggle to combine them into visually compatible outfits. Category-based rules alone cannot capture all relationships involving color, texture, pattern, and style. A generally compatible outfit may also be unsuitable for an individual's preferences. Wearable addresses these problems by generating ranked combinations exclusively from the user's own uploaded clothing and using feedback to adjust later recommendations.

The system is intended as a local, single-user wardrobe assistant rather than an online clothing marketplace or a universal measure of fashion quality.

### Objectives

1. Develop a ViT-based garment classifier targeting macro-F1 of at least 0.70 and report classification accuracy.
2. Train and evaluate an outfit compatibility model targeting ROC-AUC of at least 0.75 and four-choice fill-in-the-blank accuracy of at least 50%.
3. Implement a complete pipeline for preprocessing, feature extraction, model training, evaluation, and ranked outfit recommendation using the user's own wardrobe.
4. Develop and separately evaluate persistent adaptive preference memory based on accepted and rejected outfits, without retraining the vision model.
5. Demonstrate the pipeline through a working web interface with garment upload, classification, ranked outfits, saving, and feedback.

## Related Work

- **Polyvore outfit compatibility.** Vasileva et al. [1] introduced a type-aware approach to learning fashion compatibility and provide the outfit benchmark used in this project. Wearable uses its compatibility and fill-in-the-blank annotations but focuses on recommending combinations from an individual wardrobe.
- **Vision Transformers.** Dosovitskiy et al. [2] introduced the Vision Transformer architecture, which represents images through patch-based transformer processing. Wearable uses a pretrained ViT-B/16 as a frozen feature extractor rather than fine-tuning the entire visual encoder.
- **Set-based learning.** Zaheer et al. [3] introduced Deep Sets for permutation-invariant learning over sets. Wearable adopts a Deep Sets-style architecture with masked mean and maximum pooling so that outfit compatibility can be evaluated from a variable number of garment embeddings without depending on their input order.

The project combines these ideas with wardrobe-specific candidate generation and a persistent feedback profile. Its adaptive component is a lightweight behavioral-memory extension, not a new vision architecture or a recreation of a commercial game system.

## Methodology

### Dataset

The project uses the [Polyvore Outfits dataset](https://huggingface.co/datasets/mvasil/polyvore-outfits), specifically its disjoint configuration, pinned to revision `22cc0c748c293a598e1df561a76abe96273cb76a` in the executed notebook. The original annotations contained 16,995 training, 3,000 validation, and 15,145 test outfits (35,140 total), along with 251,008 item metadata entries. Positive and negative compatibility samples were provided separately.

The nominally disjoint partitions initially contained overlapping item IDs: 3,781 train–validation, 84 train–test, and 34 validation–test. Whole affected compatibility samples were removed, preserving test first, validation second, and training last. The notebook then compared SHA-256 fingerprints computed from decoded RGB image dimensions and pixels, removed remaining cross-split duplicates and conflicting or duplicate samples, and verified zero shared exact image hashes across the final compatibility manifests. Near-duplicate images were not separately audited.

| Processing stage | Train | Validation | Test | Total |
|---|---:|---:|---:|---:|
| Original curated outfits | 16,995 | 3,000 | 15,145 | 35,140 |
| Original compatibility samples | 33,990 | 6,000 | 30,290 | 70,280 |
| After item-ID cleaning | 22,478 | 5,909 | 30,290 | 58,677 |
| Cached garment embeddings | 62,923 | 14,620 | 70,035 | 147,578 |
| Final compatibility samples | 22,379 | 5,892 | 30,282 | 58,553 |
| Final classifier item counts | 62,772 | 14,611 | 70,033 | 147,416 |
| Valid fill-in-the-blank questions | 7,131 | 2,913 | 15,144 | 25,188 |

Compatibility samples, curated outfits, cached embeddings, classifier item counts, and completion questions are distinct units. The final compatibility samples comprise 11,265 positive and 11,114 negative training examples; 2,946 of each validation label; and 15,138 positive and 15,144 negative test examples. The ranking training question coverage is 41.96%, validation coverage is 97.10%, and test coverage is 99.99% (one question excluded).

**Garment classes:** accessories, all-body, bags, bottoms, hats, jewellery, outerwear, scarves, shoes, sunglasses, and tops. Although the classifier recognizes all 11 categories, the application generates combinations containing exactly one top, one bottom, and one pair of shoes.

**Preprocessing:** Convert images to RGB; resize to 224 × 224 and normalize with the checkpoint's ViT image processor; extract the CLS representation and apply L2 normalization. Cache float32 embeddings and image fingerprints in incremental checkpoints. No augmentation or encoder fine-tuning is evidenced in the supplied notebook. Feature extraction was performed on Google Colab using a Tesla T4 GPU.

![Polyvore sample garments](images/dataset_sample.png)

*Figure 1. Sample dataset images from the executed notebook (cell 4, zero-based index).*

### Architecture

```mermaid
flowchart TD
    A[Uploaded garment image] --> B[RGB preprocessing and ViT image processor]
    B --> C[Frozen ViT-B/16]
    C --> D[Normalized 768-d garment embedding]
    D --> E[MLP garment classifier]
    E --> F[User-confirmed category]
    D --> G[(SQLite embedding cache)]
    F --> G
    A --> H[Local image storage]
    G --> I[Generate top + bottom + shoes candidates]
    I --> J[Deep Sets compatibility model]
    I --> K[Dedicated ranking model]
    J --> L[Weighted base score]
    K --> L
    I --> M[Normalized pooled outfit embedding]
    M --> N[Cosine preference similarity]
    O[(Persistent feedback history)] --> N
    L --> P[Personalized ranking]
    N --> P
    P --> Q[Top-ranked outfit recommendations]
    Q --> R[Like or dislike]
    R --> O
```

**Visual encoder:** `google/vit-base-patch16-224-in21k`, frozen throughout training. Each image produces a 768-dimensional normalized CLS embedding.

**Garment classifier:** MLP with layers `768 → 256 → 11`, LayerNorm, ReLU, and dropout 0.3. It has 200,203 trainable parameters and uses cross-entropy loss.

**Compatibility model:** The selected baseline is a Deep Sets-style model with a shared item encoder (`768 → 256 → 256`), masked mean and maximum pooling, and a classification head (`512 → 128 → 1`). Dropout is 0.3, and the model has 328,961 trainable parameters. Binary cross-entropy with logits is used for training. Two alternatives were evaluated: a smaller regularized model and an attention-based model. The baseline was retained because it achieved the highest validation ROC-AUC.

**Dedicated ranking model:** Initializes from the selected compatibility checkpoint and fine-tunes the same architecture using cross-entropy over the candidate outfits in each fill-in-the-blank question. The original compatibility model is retained separately.

The proposal originally described a category-aware pairwise MLP. The executed implementation instead uses visual embeddings and set pooling; explicit category inputs are not passed into the compatibility model. Categories guide wardrobe candidate generation rather than serving as a separate compatibility feature. This is a methodological deviation from the proposal, not an additional completed experiment.

| Hyperparameter | Garment classifier | Selected compatibility model | Dedicated ranking model |
|---|---|---|---|
| Optimizer | AdamW | AdamW | AdamW |
| Batch size | 256 | 128 | 64 questions |
| Initial learning rate | 0.001 | 0.001 | 0.0001 |
| Weight decay | 0.001 | 0.0001 | 0.001 |
| Maximum epochs | 20 | 30 | 20 |
| Executed epochs | 13 | 13 | 12 |
| Selected epoch | 9 | 8 | 8 |
| Early stopping patience | 4 | 5 | 4 |
| Selection metric | Validation macro-F1 | Validation ROC-AUC | Validation accuracy |

The classifier and compatibility baseline use `ReduceLROnPlateau` (factor 0.5, patience 2). The notebook sets random seeds to 42 in its data preparation and selected model initialization stages. The regularized compatibility variant uses hidden dimension 128, dropout 0.5, learning rate 0.0005, and weight decay 0.001; the attention variant also uses learning rate 0.0005 and weight decay 0.001.

### Training Code Snippet

The following excerpt is adapted from the executed notebook's compatibility training loop (cells 84 and 86). The `x`, `mask`, and `y` tensors are the padded outfit embeddings, validity mask, and binary labels supplied by the data loader.

```python
criterion = nn.BCEWithLogitsLoss()
optimizer = torch.optim.AdamW(
    model.parameters(), lr=1e-3, weight_decay=1e-4
)

model.train()
for x, mask, y in loaders["train"]:
    x, mask, y = x.to(DEVICE), mask.to(DEVICE), y.to(DEVICE)
    optimizer.zero_grad()
    logits = model(x, mask)
    loss = criterion(logits, y)
    loss.backward()
    optimizer.step()
```

Full training, validation, checkpoint selection, and evaluation are documented in `Adaptive_Wardrobe_ViT_revised.ipynb`.

### Outfit Generation and Scoring

The system constructs the Cartesian product of tops, bottoms, and shoes from the user's wardrobe. For example, three tops, three bottoms, and two pairs of shoes produce 18 combinations. Missing required categories result in a request for more garments, rather than a suggestion involving items the user does not own.

For each candidate, the base score is:

$$S_{base} = 0.6\,\sigma(z_c) + 0.4\,\sigma(z_r)$$

where $$z_c$$ and $$z_r$$ are the compatibility and ranking model logits. Both components are retained separately. This score is bounded between 0 and 1 but is not a calibrated probability of user satisfaction.

### Adaptive Preference Memory

Each outfit is represented by the L2-normalized mean of its garment embeddings:

$$v_o = \frac{\bar e}{\max(\|\bar e\|_2,10^{-8})}, \qquad \bar e = \frac{1}{N}\sum_{i=1}^{N}e_i$$

The notebook updates a 768-dimensional profile using a positive direction for liked outfits and a negative direction for disliked outfits:

$$p \leftarrow p + 0.2\,d\,v_o, \qquad d\in\{-1,+1\}$$

The personalized ranking score is:

$$S_{personalized}=S_{base}+0.3\,\cos(v_o,p)$$

When the profile is zero, the preference signal is zero. The weight of 0.3 and learning rate of 0.2 are predefined experimental values, not proven optimal hyperparameters. Because the score may fall outside [0,1], the personalized rank score is displayed separately from the bounded base match score.

The web implementation derives the profile from persisted feedback-time embeddings, allowing a like or dislike to be changed or removed and allowing feedback reset to restore baseline scoring. Saving outfits is independent of feedback. The vision encoder and trained models are not updated during personalization.

### Application Implementation

Wearable uses a Next.js App Router frontend with TypeScript, CSS Modules, and React Context. The FastAPI backend exposes REST endpoints for classification, wardrobe management, recommendation generation, saved outfits, and feedback. SQLAlchemy and Alembic manage SQLite persistence; images are stored locally, and garment embeddings are cached to avoid repeated visual feature extraction. HEIC/HEIF uploads are converted to browser-compatible JPEG for display. The UI consists of Overview, My Wardrobe, Recommendations, Saved Outfits, and Preferences.

## Experiments & Results

### Metrics

Results below are from the executed notebook, using validation-based checkpoint selection and the held-out test partitions. Where a baseline is derived rather than executed, it is labeled accordingly.

#### Garment classification

| Method | Test accuracy | Test macro-F1 |
|---|---:|---:|
| Always predict training-majority class (shoes; calculated from test support) | 18.88% | 0.0289 |
| **Frozen ViT + MLP** | **93.07%** | **0.8963** |

The majority baseline is calculated from 13,225 shoe items out of 70,033 test items, with zero F1 for the ten unpredicted classes. It is not a separately executed notebook model. The classifier's test loss was 0.2442; best validation macro-F1 was 0.8993. Shoes achieved a reported F1 of 0.99, while scarves achieved 0.71, illustrating uneven per-class performance.

![Garment classifier training curves](images/classifier_training.png)

*Figure 2. Classification loss, accuracy, and macro-F1 during training (cell 134).*

#### Compatibility model selection

| Architecture | Best validation ROC-AUC | Best validation accuracy | Minimum validation loss |
|---|---:|---:|---:|
| **Baseline Deep Sets** | **0.819887** | 0.742872 | **0.525319** |
| Regularized Deep Sets | 0.818191 | 0.736592 | 0.534144 |
| Attention | 0.817841 | **0.743551** | 0.549939 |

The columns summarize independent extrema over each training history; they are not necessarily metrics from the same epoch. Only the selected baseline was evaluated in the reported final binary test.

| Selected model test metric | Result |
|---|---:|
| ROC-AUC | 0.8003 |
| Accuracy | 0.7206 |
| Positive-class F1 | 0.7371 |
| Loss | 0.6102 |
| Evaluated samples | 30,282 |

![Compatibility model training curves](images/compatibility_training.png)

*Figure 3. Baseline compatibility training and validation curves (cell 90).*

![Compatibility ROC curve](images/compatibility_roc.png)

*Figure 4. Held-out compatibility ROC curve (cell 119).*

#### Fill-in-the-blank outfit ranking

| Method | Test accuracy |
|---|---:|
| Random-choice baseline | 25.00% |
| Compatibility model | 45.19% |
| **Dedicated ranking model** | **46.19%** |

The compatibility model answered 6,844 of 15,144 evaluated questions correctly. The dedicated model improved accuracy by approximately 1.00 percentage point over compatibility scoring and 21.19 percentage points over random guessing. Its best validation accuracy was 47.96% (initially 44.83%). Neither evaluated model reached the proposed 50% completion target. The web application's weighted ensemble is used for wardrobe ranking; a separate held-out fill-in-the-blank result for that ensemble is not present in the supplied notebook.

A category-only compatibility baseline was proposed but is not implemented or reported in the supplied notebook. The architecture comparison above is not a substitute for that baseline.

#### Proposal targets

| Objective | Target | Observed result | Status |
|---|---:|---:|---|
| Garment classification macro-F1 | ≥0.70 | 0.8963 | Met |
| Compatibility ROC-AUC | ≥0.75 | 0.8003 | Met |
| Four-choice completion accuracy | ≥50% | 45.19% compatibility / 46.19% dedicated ranking | Not met |
| Adaptive preference memory | Demonstrate ranking adaptation | 12/18 changed ranks | Demonstrated |

#### Adaptive preference experiment

The controlled experiment used eight personal wardrobe images: three tops, three bottoms, and two pairs of shoes. It generated 18 combinations, recorded a like for the original second-ranked outfit and a dislike for the original third-ranked outfit, then reranked all candidates.

| Measurement | Result |
|---|---|
| Outfits with changed ranks | 12/18 (66.67%) |
| Liked outfit | Rank 2 → 2; score 0.754677 → 0.874246 |
| Disliked outfit | Rank 3 → 9; score 0.731685 → 0.612116 |
| Other combination | Rank 8 → 4 |
| Preference persistence | Passed; two interactions, 768 dimensions |

The liked outfit's score increased even though its position did not change. The results demonstrate measurable adaptation, including effects on other combinations, but do not establish increased user satisfaction or generalization across users.

### Demo

![Notebook wardrobe demo](images/wardrobe_demo.png)

*Figure 5. Eight uploaded wardrobe images classified in the notebook (cell 181).*

![Baseline ranked outfits](images/baseline_outfits.png)

*Figure 6. Top five baseline outfits from the notebook (cell 187).*

![Personalized ranked outfits](images/personalized_outfits.png)

*Figure 7. Top five outfits after the controlled feedback experiment (cell 196).*

The integrated web application provides the same core workflow: upload a garment, review its predicted category, confirm it, generate ranked outfits, save combinations, and like or dislike outfits to influence future rankings. The Preferences page displays previously liked outfits and allows feedback history to be reset.

Following backend integration and stabilization, 27 backend pytest tests passed, along with TypeScript, ESLint, production build, and Playwright end-to-end checks. The earlier local/API parity test reported zero numerical difference on the tested 18 combinations and 0.5423 seconds of recommendation latency with cached embeddings. These are implementation test results reported during development, not independent notebook benchmark measurements. The eight-image real wardrobe smoke test achieved 8/8 correct classifications; this small test is not a general accuracy estimate.

#### Web Application Screenshots

![Automatic garment classification](images/screenshots/Classification.png)

*Figure 8. Automatic garment classification with category prediction and confidence score.*

![Outfit recommendations](images/screenshots/Recommendations-Page.png)

*Figure 9. Ranked outfit recommendations generated from the user's wardrobe.*

![Outfit recommendation details](images/screenshots/View_Recommendation-Modal.png)

*Figure 10. Outfit details showing garments, scoring breakdown, and user feedback controls.*

#### Application Demo

[![Watch the Wearable Demo](https://img.youtube.com/vi/bzdukhbaoQ8/maxresdefault.jpg)](https://youtu.be/bzdukhbaoQ8)

## Discussion

### Strengths

- Item-ID and exact image-hash leakage checks improve the reliability of the held-out evaluation.
- The frozen ViT encoder and cached embeddings reduce repeated computation.
- The model recognizes 11 categories and supports manual correction of garment predictions.
- Masked set pooling permits variable-length outfits at model level, while the application uses a deliberately constrained three-garment candidate generator.
- Adaptive preference memory adjusts ranking without expensive retraining and supports reversible feedback.
- The web application makes the trained pipeline usable outside Google Colab.

### Limitations

- Fill-in-the-blank accuracy remained below the proposed 50% target. Training curves show falling training loss but worsening validation loss at later epochs, indicating overfitting despite early stopping.
- A category-only compatibility baseline and a separate ensemble completion benchmark are not reported. The majority-class result above is derived, not an independently executed experiment.
- The Polyvore dataset contains curated fashion images; performance on user photographs with clutter, shadows, or unusual angles may differ. The eight-image demonstration is too small for broad conclusions.
- Exact-hash cleaning does not rule out visually similar near-duplicates. The conservative filtering also reduced ranking training coverage substantially.
- The application generates only top–bottom–shoe combinations. Other recognized categories are not yet included in generated outfits.
- Compatibility and preference scores are relative model outputs, not universal judgments of style or calibrated probabilities.
- Personalization was demonstrated with two simulated feedback interactions on one wardrobe, not a user study. Saved and previously rated outfit combinations are excluded during recommendation generation to encourage discovery. This may exhaust the available combinations in smaller wardrobes.

- The current application is a single-user local system without account authentication or production multi-user isolation. The backend reports a 5,000-candidate limit for recommendation generation; larger wardrobes require bounded processing or further search strategies.

### Insights

The best validation ROC-AUC came from the baseline architecture rather than either of the more complex variants. Ranking fine-tuning improved completion accuracy modestly, while the preference experiment changed relative ordering without updating model weights. Together, these findings support the use of lightweight prediction heads and a separate feedback layer over reusable pretrained embeddings, while leaving room for improved outfit completion and discovery.

## Ethical Considerations

- **Bias and representation:** Curated outfits reflect the preferences and coverage of the dataset's contributors. Fashion varies across cultures, contexts, and individuals; recommendations should not be treated as objective standards. The notebook does not establish gender-specific performance or demographic fairness.
- **Privacy:** Wardrobe images, embeddings, saved outfits, and feedback are stored locally in the current implementation. Users should avoid uploading photos with identifiable people or sensitive backgrounds. Local storage is not equivalent to access control; authentication and multi-user isolation are not implemented.
- **Transparency and autonomy:** Users may correct classification predictions, save or remove outfits independently of feedback, and reset learned preferences. The system should present scores as model-derived estimates and avoid unsupported explanations.
- **Data rights and responsible use:** Respect the Polyvore dataset's research-use and attribution requirements. Do not publish dataset files, personal photographs, private credentials, or model assets without appropriate permission. The app is designed for wardrobe recommendation, not surveillance or assessment of personal appearance.

## Conclusion

Wearable demonstrates an end-to-end wardrobe recommendation system based on frozen Vision Transformer features, garment classification, set-based compatibility learning, dedicated outfit ranking, and persistent adaptive preference memory. The classifier and compatibility model exceeded their proposed macro-F1 and ROC-AUC targets, respectively, while outfit completion fell short of the 50% target. The feedback experiment demonstrated that recommendations could adapt without retraining, and the local web application integrated the trained components into a usable interface.

Future work includes evaluating a category-only compatibility baseline, improving fill-in-the-blank ranking and garment coverage, conducting a user study to measure actual preference satisfaction, and improving recommendation diversity. The present implementation retains the original three-category wardrobe demonstration scope.

## Installation

The web application is intended to run locally. Inside this repository, the application resides in `final-project/Wearable/` (with the Next.js frontend at `final-project/Wearable/` and Python backend/ML modules in `final-project/Wearable/backend/` and `final-project/Wearable/ml/`). Consult `final-project/Wearable/backend/README.md` for the exact environment and migration commands.

### 1. Navigate to the application and install dependencies

From the CSC173 repository root (or after cloning the standalone [BolandoKen/wearable](https://github.com/BolandoKen/wearable.git) repository):

```bash
cd final-project/Wearable
npm ci
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r ml/requirements.txt -r backend/requirements.txt
```

The development report records Python 3.14 on Apple Silicon. Use a Python version supported by the pinned project dependencies. CPU fallback is supported; the first model load may require an internet connection to retrieve the pretrained encoder from Hugging Face.

### 2. Verify trained weights

The three final trained inference checkpoints and category mapping are located in `final-project/Wearable/ml/models/`:

```text
final-project/Wearable/ml/models/
├── garment_classifier.pt
├── baseline_compatibility_model.pt
├── outfit_ranking_model.pt
└── category_names.json
```

The entire training dataset is not required for inference. The pipeline uses `google/vit-base-patch16-224-in21k` for the pretrained encoder.

### 3. Configure and start the backend

Follow the migration instructions in `final-project/Wearable/backend/README.md` to initialize or upgrade the SQLite database (using Alembic). The documented migration history includes the initial schema and subsequent predicted-category and feedback-embedding migrations.

From `final-project/Wearable/`, with the virtual environment activated:

```bash
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

API documentation: <http://localhost:8000/docs>  
Health check: <http://localhost:8000/health>

### 4. Start the frontend

In a separate terminal at `final-project/Wearable/`, create `.env.local` if you need to override the default backend URL:

```dotenv
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

```bash
npm run dev
```

Open <http://localhost:3000>. For a new installation, add at least one top, one bottom, and one pair of shoes to generate recommendations. Existing wardrobe records are restored from SQLite.

### 5. Dependencies and verification

Use `final-project/Wearable/ml/requirements.txt` and `final-project/Wearable/backend/requirements.txt` rather than an invented version list. The reported dependencies include PyTorch, Transformers, NumPy, Pillow, pillow-heif, FastAPI, Uvicorn, SQLAlchemy, Alembic, Pydantic Settings, python-multipart, pytest, and httpx. Frontend dependencies are defined in `final-project/Wearable/package.json` and its lockfile.

From `final-project/Wearable/`:

```bash
python -m pytest backend/tests
npx tsc --noEmit
npm run lint
npm run build
```

Use the repository's documented Playwright command for full browser integration tests. Keep runtime databases, uploaded garment images, experimental checkpoints, and environment secrets out of Git.

## References

[1] Vasileva, M. I., Plummer, B. A., Dusad, K., Rajpal, S., Kumar, R., & Forsyth, D. (2018). *Learning Type-Aware Embeddings for Fashion Compatibility*. European Conference on Computer Vision (ECCV). https://arxiv.org/abs/1803.09196

[2] Dosovitskiy, A., et al. (2021). *An Image Is Worth 16×16 Words: Transformers for Image Recognition at Scale*. International Conference on Learning Representations (ICLR). https://arxiv.org/abs/2010.11929

[3] Zaheer, M., et al. (2017). *Deep Sets*. Advances in Neural Information Processing Systems. https://arxiv.org/abs/1703.06114

[4] Polyvore Outfits dataset, Hugging Face distribution. https://huggingface.co/datasets/mvasil/polyvore-outfits

[5] Google, pretrained ViT-B/16 checkpoint used in the implementation. https://huggingface.co/google/vit-base-patch16-224-in21k

## GitHub Pages

[View the final project documentation](https://bolandoken.github.io/bolando-csc173-activity/final-project/)