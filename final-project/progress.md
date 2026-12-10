# CSC173 Deep Computer Vision Project Progress Report
**Student:** Jan Atkinson Bolando, 2023-1864  
**Date:** December 10, 2026  
**Repository:** [https://github.com/BolandoKen/wearable](https://github.com/BolandoKen/wearable)  
**Project:** Adaptive Wardrobe Recommendation Using Vision Transformers (Wearable)

## 📊 Current Status
| Milestone | Status | Notes |
|-----------|--------|-------|
| Dataset Preparation | ✅ Completed | Polyvore data cleaned; 147,578 unique garments reported |
| Initial Training | ✅ Completed | Frozen ViT-B/16 feature extractor and trained garment classifier and compatibility model |
| Baseline Evaluation | ✅ Completed | Classifier and compatibility model evaluated; detailed baseline comparison to be included in final report |
| Model Fine-tuning | ✅ Completed | Dedicated outfit ranking model trained; ViT encoder remains frozen |
| Adaptive Preference Memory | ✅ Completed | Feedback-based reranking without retraining; 12/18 outfits changed rank in controlled test |
| Web Application | ✅ Completed | Responsive Next.js frontend integrated with FastAPI, SQLite, and local image storage |
| Final Testing | ⏳ In Progress | 25/25 backend tests and Playwright integration tests passed; final manual checks pending |

## 1. Dataset Progress
- **Dataset:** Polyvore Outfits Dataset (disjoint annotations).
- **Total images:** 147,578 unique garments reported in the cleaned manifests and 147,578 extracted embeddings; 147,416 garment features reported across classifier partitions. These are different processing-stage counts, not a verified final unique-image total.
- **Train/Val/Test split:** 22,478 / 5,909 / 30,290 compatibility samples (58,677 total). These counts refer to compatibility samples, not individual images or classifier partitions.
- **Classes implemented:** 11 classes — tops, bottoms, shoes, all-body, outerwear, accessories, bags, hats, jewellery, scarves, and sunglasses. Outfit generation currently uses tops, bottoms, and shoes only.
- **Preprocessing applied:** Disjoint dataset partitions, item/image overlap checks and cleaning, RGB conversion, resizing to 224 × 224 pixels and normalization using the pretrained ViT image processor. Extracted L2-normalized 768-dimensional CLS embeddings for reuse during training and inference.

**Sample data preview:**  
Pending attachment: representative Polyvore garment images from the prepared dataset.
<!-- Add images/dataset_sample.png and uncomment the following line once the actual asset is available. -->
<!-- ![Dataset Sample](images/dataset_sample.png) -->

## 2. Training Progress

Training and evaluation of the garment classifier, compatibility model, and dedicated outfit ranking model have been completed. ViT-B/16 is used as a frozen feature extractor. Adaptive preference memory reranks outfits using the cosine similarity of pooled outfit embeddings to a persistent feedback profile, without retraining the models.

**Training Curves (so far)**  
Pending attachment: actual loss and validation metric curves from `Adaptive_Wardrobe_ViT_revised.ipynb`. Object-detection mAP is not applicable to this classification and recommendation project.
<!-- Replace these commented links with the actual exported curve filenames when available. -->
<!-- ![Loss Curve](images/loss_curve.png) -->
<!-- ![Validation Metric Curve](images/validation_curve.png) -->

**Current Metrics:**
| Metric | Reported Result | Proposal Target |
|--------|-----------------|-----------------|
| Garment classification macro-F1 (test) | Approximately 90% | ≥70% |
| Garment classification macro-F1 (validation) | 89.93% | ≥70% (overall goal) |
| Compatibility ROC-AUC (test) | 80.03% | ≥75% |
| Fill-in-the-blank accuracy | 45.19% | ≥50% (not reached) |
| Dedicated outfit ranking accuracy | 46.19% | Not separately specified |
| Adaptive ranking change rate | 66.67% (12/18 outfits) | Demonstrate adaptation |

**System Validation:**
- Correctly classified 8/8 real HEIC clothing images in a local smoke test, generating all 18 valid outfit combinations.
- Local inference time: 2.211 seconds on Apple Silicon MPS; API recommendation latency with cached embeddings: 0.5423 seconds in the reported test.
- API ranking scores matched the local notebook-derived pipeline on the tested inputs (reported numerical difference: 0.00e+00).
- In the controlled preference-memory experiment, the disliked outfit moved from Rank 3 to Rank 9; preference persistence was verified.
- Integrated all five responsive web application pages with live backend APIs; latest automated verification: 25/25 pytest tests, Playwright E2E, TypeScript, ESLint, and production build passed.

The reported eight-image test is a functional validation, not general classification accuracy. The controlled feedback experiment demonstrates ranking adaptation, not improved user satisfaction. Exact train/validation loss values, final epoch counts, and full baseline metrics require extraction from the executed notebook; no values have been estimated for these fields.

## 3. Challenges Encountered & Solutions
| Issue | Status | Resolution |
|-------|--------|------------|
| Dataset overlap and inconsistent metadata | ✅ Addressed | Cleaned manifests and preserved disjoint partitions; final sample counts to be reconciled in the report |
| Repeated visual feature extraction | ✅ Fixed | Cached 768-dimensional embeddings in SQLite for reuse during recommendation generation |
| HEIC images classified but not displayed in the browser | ✅ Fixed | Added backend HEIC-to-JPEG conversion and repair of existing records |
| Stale garment details when replacing uploaded images | ✅ Fixed | Disabled occupied dropzone and reset metadata and classification state on replacement |
| Missing required garment categories | ✅ Handled | Report missing categories rather than recommend garments the user does not own |
| Preferences stored but initially not influencing rankings | ✅ Fixed | Integrated persistent feedback-based adaptive reranking using the notebook's preference-memory mechanism |
| Repeated recommendations of previously liked outfits | ⏳ Planned | Exclude exact reviewed combinations before top-k selection while retaining feedback embeddings |
| Fill-in-the-blank accuracy below the proposed target | ⚠️ Below target | Report the actual result and discuss limitations; no additional training is currently planned |

## 4. Next Steps (Before Final Submission)
- [ ] Implement and verify reviewed-outfit exclusion to improve recommendation discovery without changing the validated scoring formula.
- [ ] Complete final manual acceptance testing of image upload, outfit generation, feedback, reset, persistence, and responsive layouts.
- [ ] Export actual dataset previews, training curves, final dataset counts, and baseline comparison results from the executed notebook.
- [ ] Finalize the README.md with model architecture, evaluation results, limitations, installation instructions, and deviations from the proposal.
- [ ] Prepare a five-minute demonstration video and final presentation materials.
- [ ] Review Git exclusions and submit the verified implementation and research notebook.
