![M. Rifqi Dzaky Azhad. Modelling, Computer Vision, and Medical Imaging.](https://raw.githubusercontent.com/Liamours/Liamours/refs/heads/main/assets/cover.svg)

[Portfolio](https://portofolio-app-puce.vercel.app) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/rifqiazhad0210/) &nbsp; / &nbsp; [Email](mailto:rifqiazhad21@gmail.com)

I’m building **Telplastina**, an offline app for reviewing bone scans, and **Telrax**, a platform for chest X-ray analysis.

## Selected research

[![ScintiGround-38K. Locating lesions on bone scans. Read the journal article.](https://raw.githubusercontent.com/Liamours/Liamours/refs/heads/main/assets/scintiground.png)](https://link.springer.com/article/10.1007/s10278-026-02567-x)

I built [ScintiGround-38K](https://github.com/Liamours/wbbs-vlm-experiment) to test whether a model can answer a question about a bone scan and mark the right lesion.

[![Classifying chest X-rays. Model attention map and IBIOMED 2026 poster. View the study code.](https://raw.githubusercontent.com/Liamours/Liamours/refs/heads/main/assets/chest-xrays.png)](https://github.com/Liamours/research-cxr-hierarchical_classification)

A model can flag a subtype of pneumonia and still rule out pneumonia. I tested a [training rule](https://github.com/Liamours/research-cxr-hierarchical_classification) to reduce these contradictions.

[![Identifying birds by their calls. Spectrogram and ICITACEE 2025 poster. Read the conference paper.](https://raw.githubusercontent.com/Liamours/Liamours/refs/heads/main/assets/bird-calls.png)](https://ieeexplore.ieee.org/document/11233192)

I adapted BirdNET to recognise 200 bird species by sound. [NUSA Aves](https://github.com/Liamours/nusa-aves) identifies calls offline.

---

<details>
<summary><strong>Projects</strong></summary>

**In progress**

- **[NUSA Aves](https://github.com/Liamours/nusa-aves)**<br>
  Fine-tuning BirdNET on 200 species improved macro F1 from 53.6% to 65.9%. The model runs in Docker and in an offline Flutter app. NUSA Aves was one of 80 finalists at BRIN AIDeaNation 2026.
- **Telplastina**<br>
  I built TelplastinaV2 in Rust with GPUI. Researchers can edit bone outlines, compare scores by region and export a report.
- **Telrax**<br>
  I redesigned the clinical web app for chest X-ray analysis and set up continuous integration with Playwright end-to-end tests.
- **[Tuberculosis lesion localization](https://github.com/Liamours/research-cxr-localization)**<br>
  A DenseNet121 classifier reached an AUROC of 0.77 on the external Montgomery dataset. Of 17 detectors, YOLO11m performed best with a mAP@0.5 of 0.808. A dataset audit identified a duplicate public dataset.
- **[Tuberculosis severity scoring](https://github.com/Liamours/timika30k-dataset)**<br>
  The pipeline calculates the Timika score from lung masks, opacification by zone and the presence of cavities. PSPNet achieved a Dice score of 0.870 against 138 masks drawn by radiologists.

**Completed**

- **[PACT](https://github.com/Liamours/viskom-safety_equipment)**<br>
  When workers stand close together, a helmet can appear to belong to the wrong person. We used head and torso positions to match each helmet and vest to its wearer.
- **[Hotel selection for new travel partners](https://github.com/Liamours/icoict26-challenge-b2b_travel_platform)**<br>
  I trained a model on 3.69 million listings from four providers to group hotels by destination and quality. Our team won the Travlr Data Challenge.
- **[Bone metastasis diagnosis](https://github.com/Liamours/wbbs-nnunetv2)**<br>
  I trained nnU-Net v2 to outline 12 skeletal regions in whole-body scans. The software measures the share of each region affected by metastases and classifies each patient.
- **[Driver fatigue detection](https://github.com/TelU-TransTrack-Fatigue-Detection/transtrack-cloud-review)**<br>
  I built the pipeline for cleaning and labelling 71,129 mining fleet dashcam clips and the production service that flags signs of fatigue.
- **[Multimodal deepfake detection](https://github.com/Liamours/research-deepfake_classification)**<br>
  The detector uses VideoMAE and Whisper with a mixture of experts and domain-adversarial training. It runs faster than real time on a laptop GPU and reports whether audio or video drove each decision.
- **BHT Nexus**<br>
  I automated publication tracking across SINTA, Google Scholar and DOI records. I also built a document search tool with Docling, Llama and Ollama.
- **[Retogen](https://github.com/Liamours/aplikasi_berbasis_platform-retogen)**<br>
  The article management platform supports nested comments and JWT authentication. The test suite includes 185 automated tests.

</details>

<details>
<summary><strong>Publications and datasets</strong></summary>

[ORCID](https://orcid.org/0009-0009-8448-9678)

- [ScintiGround-38K: A Grounded Visual Question Answering Benchmark for Paired Anterior-Posterior Bone Scintigraphy](https://link.springer.com/article/10.1007/s10278-026-02567-x)<br>
  *Journal of Imaging Informatics in Medicine*, 2026 &nbsp; [Code](https://github.com/Liamours/wbbs-vlm-experiment) &nbsp; [Data](https://doi.org/10.5281/zenodo.23233757)
- [From Segmentation to Biomarker Quantification: A Deep Learning Framework for Metastases Detection in Bone Scans](https://doi.org/10.1016/j.knosys.2026.116681)<br>
  *Knowledge-Based Systems*, 2026 &nbsp; [Code](https://github.com/Liamours/wbbs-biomarker-quantification) &nbsp; [Data](https://zenodo.org/records/21450443)
- [Deep Learning-based Segmentation of Whole-body Bone Scan Images Using nnU-Netv2](https://doi.org/10.22266/ijies2026.0731.46)<br>
  *International Journal of Intelligent Engineering and Systems*, 2026 &nbsp; [Code](https://github.com/Liamours/wbbs-nnunetv2) &nbsp; [Data](https://zenodo.org/records/20342310)
- [Provider-Aware Contrastive Learning for Accommodation Quality Embeddings in Multi-Provider B2B Travel Platforms](https://ieeexplore.ieee.org/document/11664785)<br>
  *ICoICT*, 2026 &nbsp; [Code](https://github.com/Liamours/icoict26-challenge-b2b_travel_platform)
- [Gated Mixture-of-Experts Fusion for Multimodal Deepfake Detection Under Mixed Manipulation Scenarios](https://ieeexplore.ieee.org/document/11754844)<br>
  *ICoDSA*, 2026 &nbsp; [Code](https://github.com/Liamours/research-deepfake_classification)
- [PACT: Compliance Reporting in PPE Detection Based on Pose-Anchored Body Region Assignment](https://ieeexplore.ieee.org/document/11666600)<br>
  *ICERA*, 2026 &nbsp; [Code](https://github.com/Liamours/viskom-safety_equipment)
- Does Hierarchy-Consistency Regularization Help Multi-Label Chest Radiograph Classification? Evidence from a Seven-Dataset Pooled Corpus<br>
  *IBIOMED*, 2026 &nbsp; [Code](https://github.com/Liamours/research-cxr-hierarchical_classification)
- [Enabling Lesion-Level Bone Metastasis Classification from Bounding-Box Annotations in Whole-Body Bone Scintigraphy](https://ssrn.com/abstract=7268579)<br>
  *Engineering Applications of Artificial Intelligence*, 2026 (under review)
- [Deep Learning for Bird Identification Using Sound: Enhancing Avian Monitoring and Conservation in Indonesia and Malaysia](https://ieeexplore.ieee.org/document/11233192)<br>
  *ICITACEE*, 2025

**Books and copyright registrations**

- CS Unplugged: Box Sorting Game (e-book contributor)<br>
  *Telkom University*, 2025 &nbsp; [Link](https://btp.telkomuniversity.ac.id/landing/ip/HCNA1501256149)
- Mask Image of Whole-Body Bone Scan Image Dataset (co-inventor, 7th of 7)<br>
  *Copyright EC002025027814, Indonesian Ministry of Law*, 2025
- Aplikasi Deteksi Penyebaran Kanker pada Citra Sidik Tulang (co-inventor, 5th of 11)<br>
  *Copyright EC002025129592, Indonesian Ministry of Law*, 2025

</details>

<details>
<summary><strong>Education and awards</strong></summary>

**Telkom University**<br>
Bachelor of Informatics, expected May 2027. GPA of 4.00 / 4.00 through semester six. I received the Beasiswa Unggulan scholarship in 2023.

**Awards**

- **2nd place, team leader**<br>
  GEMASTIK, Scientific Paper Division, national final ([code](https://github.com/ferrets-forecasters/deepfake-reliable-detection)), 2026
- **1st place**<br>
  Travlr Data Challenge, ICoICT Challenge Track, 2026
- **3rd place**<br>
  LOGIKA UI, University Essay Competition, 2026
- **Best Proposal Honorable Mention, team leader (diabetes detection from tongue images, MobileNetV2 and ViT)**<br>
  ADIKARA, School of Computing, Telkom University, 2024
- **National qualifier, D3/D4/S1 category, one of 40 teams**<br>
  Samsung Solve for Tomorrow, 2025
- **Finalist, national pitching round**<br>
  BRIN AIDeaNation, 2026
- **Top 25**<br>
  Data Slayer 2.0 Data Science Competition, 2025
- **3rd place**<br>
  CCI Summit Kaggle Data Research Competition, 2024

</details>

<details>
<summary><strong>Experience, teaching and service</strong></summary>

**Experience**

- **Student Staff**<br>
  CoE Biomedical & Healthcare Technology, Telkom University, November 2026 to present
- **Research Assistant, Tuberculosis Chest X-Rays**<br>
  RC3ID, Universitas Padjadjaran, July 2026 to December 2026
- **Research Assistant, Chest X-Ray Analysis**<br>
  Telkom University, 2026 to present
- **Dashboard Automation Specialist**<br>
  CoE BHT, Telkom University, June 2026 to October 2026
- **AI Engineer Intern**<br>
  Bandung Techno Park, Trans Track, March 2025 to June 2026
- **Data Scientist Intern**<br>
  HUMIC Engineering, Telkom University, April 2026 to June 2026
- **Research Assistant, Bird Sound Identification**<br>
  Telkom University, November 2024 to December 2025
- **Research Assistant, Whole-Body Bone Scintigraphy**<br>
  Telkom University, August 2024 to February 2025
- **Member, Data Research Division**<br>
  Central Computer Improvement (CCI), Telkom University, August 2023 to May 2024

**Teaching**

- **Assistant Lecturer, Computer Vision**<br>
  Telkom University, September 2026 to present
- **DigiStar Speaker**<br>
  Digital Application Camp, July 2025. I taught participants to classify hand signs from photographs.
- **Assistant Lecturer**<br>
  Programming and Algorithms II, February 2025 to June 2025
- **Assistant Lecturer**<br>
  Calculus I, September 2024 to January 2025
- **Study Group Coordinator**<br>
  AI Lab, Telkom University, June 2025 to February 2026
- **Study Group Member**<br>
  AI Lab, Telkom University, October 2024 to February 2025

**Service**

- **Paper Reviewer and Room Coordinator**<br>
  ICoICT, August 2024 to September 2024
- **Staff, Research and Development**<br>
  IEEE Student Branch, Telkom University, January 2025 to January 2026
- **Registration Committee**<br>
  Bebras, Telkom University Bureau, November 2025 to January 2026
- **Education Volunteer**<br>
  Bebras, Telkom University, September 2024 to November 2024

</details>

<details>
<summary><strong>Tools and models</strong></summary>

**Languages**<br>
Python, C++, Go, TypeScript, Rust

**Modelling and vision**<br>
PyTorch, TensorFlow, Hugging Face Transformers, OpenCV, scikit-learn

**Software development**<br>
Docker, FastAPI, PostgreSQL, React, Vue, Tauri, SQLite, Podman, Ollama, MongoDB, pytest

**Models**<br>
nnU-Net v2, BiomedCLIP, VideoMAE, Whisper, BirdNET, DenseNet121, YOLO11, PSPNet, SAM, MedSAM, Llama, XGBoost, LightGBM

**Research tools**<br>
MediaPipe, librosa, Docling, Conda, LaTeX, Zotero, Parsifal

</details>

<details>
<summary><strong>Certifications and language tests</strong></summary>

**[Certificates](https://t.ly/MPcDg)**

- **Azure AI Fundamentals**<br>
  Microsoft, March 2026
- **Google AI Professional Certificate**<br>
  Google (Coursera), October 2026
- **Google Business Intelligence Professional Certificate**<br>
  Google (Coursera), October 2026
- **Google Data Analysis with Python Specialization**<br>
  Google (Coursera), October 2026

**Language tests**

- **English Proficiency Test (EPrT)**<br>
  577 / 677, August 2023
- **English Communication Competence Test (ECCT)**<br>
  3.75 / 4.0, February 2024

</details>
