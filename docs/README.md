# AI Prosthetics & Orthotics Lab — Evidence Registry, Clinical Rules & Catalog (`v3`)

This directory contains the curated, evidence-based **Knowledge Base (KB) Master Catalog**, **Clinical Rules for RAG**, **Prosthetic/Orthotic Component Catalog**, and **Computer Vision (CV) Datasets & Tools Registry** for the AI Prosthetics & Orthotics Lab project.

---

## 📦 Repository Contents

| File | Description | Primary Consumer |
| :--- | :--- | :--- |
| `AI_Prosthetics_Lab_Evidence_and_Catalog_v3.xlsx` | Master multi-sheet workbook (Dashboard, Literature Registry, Clinical Rules, Component Catalog, Datasets & Tools). | Full Team / Clinical Lead |
| `Clinical_Rules_RAG.csv` | **60 structured evidence-based clinical rules, biomechanical thresholds, and red flags** (`RUL-001` to `RUL-060`) mapped to `UC-01`–`UC-11`. | RAG / LLM & CV Engineers |

---

## 📊 Knowledge Base Summary (`v3`)

* **36 Primary Literature Sources (`LIT-001` – `LIT-036`):**
  * **Tier 1 — Critical Core Guidelines (3):** VA/DoD 2024 Lower Limb Amputation CPG, WHO Standards for Prosthetics & Orthotics, and Stevens et al. Prosthetic Foot Selection CPG.
  * **Tier 2 — High-Priority Systematic Reviews & Textbook Chapters (30):** Open-access systematic reviews/meta-analyses + extracted reference chapters from *AAOS Atlas of Amputations (4th Ed.)*, *Orthotics & Prosthetics in Rehabilitation (4th Ed., Elsevier 2020)*, and *Braddom's PM&R (6th Ed., 2021)*.
  * **Tier 3 — Supporting CV & Biomechanical Studies (3):** Foot alignment gait study, Zero-Shot Pose Estimation for Prosthetics (`Zhou et al., 2025`), and `ProGait` ICCV 2025 benchmark.
* **60 Clinical Rules & Red Flags (`RUL-001` – `RUL-060`):** Covers Transtibial/Transfemoral prosthetics, AFO/KAFO/Knee orthoses, High-Risk Diabetic Foot (`ABI`, Toe Pressure, Charcot Foot, `TCC`), socket/skin care, `MPK` safety, and longitudinal `MDC90` benchmarks.
* **20 Prosthetic & Orthotic Components:** Mapped by K-level (`K1`–`K4`), clinical indications, and contraindications.
* **18 Datasets & CV Tools:** Includes `OpenCV`, `MediaPipe Pose Landmarker`, `YOLO Pose`, `OpenCap`, `OpenSim`, `ProGait`, and local clinical video pipeline specifications.

---

## 🎥 Notes for the Computer Vision (CV) Team

1. **Biomechanical Thresholds Ready for `Gait Analysis`:** Reference sagittal joint angles (`RUL-055`), gait speed tiers (`>0.8 m/s` community, `0.5–0.8 m/s` limited, `<0.5 m/s` household — `RUL-031`), step width (`7–8 cm`), pelvic drop (`>5°`), and `MDC90` longitudinal change thresholds (`RUL-045`) are available in `Clinical_Rules_RAG.csv`.
2. **Prosthetic Joint Tracking Caveat:** Off-the-shelf pose models (`MediaPipe`, `YOLO Pose`) are trained on intact human limbs and may drift on metallic/carbon prosthetic joints. If instability occurs during testing, refer to `LIT-012` (*Zhou et al., 2025*) and `DST-011` (*ProGait*).
3. **2D Images vs. Video:** Use **Static 2D images** for static alignment checks (pylon verticality, pelvic tilt, base of support) and **Video** for dynamic gait metrics (cadence, stance symmetry, vaulting, circumduction, whips).

---

## ⚖️ Licensing, Copyright & Privacy Guardrails

* **Copyrighted Textbooks (`REF_ONLY_*`):** Full textbook PDFs and extracted chapters are stored **exclusively in the team's private Google Drive** (`04_Textbooks_Internal_Reference_Only`) for internal clinical verification and **must NEVER be uploaded to GitHub**. Only structured, cited clinical rules are included here.
* **Open-Access Papers (`LIT-001` – `LIT-017`):** Organized by `kb_priority` (`Tier 1`–`Tier 3`) in the shared Google Drive `AI_Prosthetics_Lab_KB` folder for RAG ingestion.
* **Local Clinical Videos (`DST-012`):** Require explicit written permission from partner centers, mandatory automated face blurring (`OpenCV`), removal of all patient identifiers, and private internal storage only.
