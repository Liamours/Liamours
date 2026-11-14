<img src="https://raw.githubusercontent.com/Liamours/Liamours/main/assets/header-dark.svg#gh-dark-mode-only" alt="M. Rifqi Dzaky Azhad, deep learning for medical imaging and industrial AI, Telkom University"/>
<img src="https://raw.githubusercontent.com/Liamours/Liamours/main/assets/header-light.svg#gh-light-mode-only" alt="M. Rifqi Dzaky Azhad, deep learning for medical imaging and industrial AI, Telkom University"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1A1A1A?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rifqiazhad0210/)
[![Email](https://img.shields.io/badge/Email-1A1A1A?style=flat-square&logo=gmail&logoColor=white)](mailto:rifqiazhad21@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-E85D04?style=flat-square&logoColor=white)](https://portofolio-app-puce.vercel.app)
[![Certificates](https://img.shields.io/badge/Certificates-0E7490?style=flat-square&logoColor=white)](https://t.ly/MPcDg)

S1 Informatika at Telkom University, GPA 4.00 / 4.00, graduating May 2027. 2nd place at GEMASTIK 2026 and 1st place at the ICoICT 2026 Challenge Track.

Currently building Telplastina WBBS and a multi-task chest X-ray platform.

---

## Projects

| Project | Result | Status |
|---|---|---|
| [Bone metastasis diagnosis](https://github.com/Liamours/wbbs-nnunetv2)<br/>nnU-Net v2 skeletal segmentation, biomarker quantification, patient-level classification | Segmentation into 12 anatomical regions and biomarker quantification, published in Knowledge-Based Systems and IJIES | Completed |
| [NUSA Aves](https://github.com/Liamours/nusa-aves)<br/>Passive acoustic monitoring for endemic and endangered birds, fine-tuned BirdNET shipped as a Docker CLI and an offline Flutter app | Fine-tuning raised macro F1 from 53.56 to 65.90 across 200 species. One of 80 finalists, BRIN AIDeaNation 2026 | In Progress |
| [Driver fatigue detection](https://github.com/TelU-TransTrack-Fatigue-Detection/transtrack-cloud-review)<br/>Data pipeline and inference service for a fatigue model on mining fleet dashcams | Built the data cleaning and labelling pipeline (71,129 clips) and the production inference service | Completed |
| [Multimodal deepfake detection](https://github.com/Liamours/research-deepfake_classification)<br/>VideoMAE and Whisper encoders, modality-aware mixture of experts, domain-adversarial training | Runs faster than real time on a consumer laptop GPU. A modality reliability gate reports which modality drove each verdict. Accepted at ICoDSA 2026 | Completed |
| Telplastina WBBS<br/>Offline bone scintigraphy workstation: Tauri 2 and Rust shell, Vue 3 interface, Axum server, FastAPI inference, one executable with no network calls | Multitask nnU-Net with two decoders on a shared encoder. Offline installer cut 65% to 426 MB, output pixel-identical | In Progress |
| Telrax<br/>Multi-task chest X-ray analysis platform, web application and CI pipeline | Redesigned the clinical web application and built its CI, including Playwright end-to-end tests | In Progress |
| [Tuberculosis lesion localization](https://github.com/Liamours/research-cxr-localization)<br/>Two-stage chest X-ray pipeline: DenseNet121 classifier, YOLO detector | Best detector YOLO11m, mAP@0.5 0.808 over 17 variants. Classifier AUROC 0.77 on the external Montgomery set. Dataset audit found one public dataset is a full duplicate of another | In Progress |
| [Tuberculosis severity scoring](https://github.com/Liamours/timika30k-dataset)<br/>Timika score from lung segmentation, per-zone opacification, cavity bonus; reproducible corpus pipeline | PSPNet lung segmentation Dice 0.870 against 138 radiologist-drawn masks | In Progress |
| CoE BHT dashboard automation<br/>Retrieval-augmented generation over research documents (Docling, Ollama Llama) and SINTA, Google Scholar and DOI scrapers | Automated data collection for research KPI dashboards | Completed |
| ADIKARA 2024 proposal<br/>Non-invasive diabetes detection from tongue images, MobileNetV2 and ViT | Best Proposal Honorable Mention | Completed |
| [Retogen](https://github.com/Liamours/aplikasi_berbasis_platform-retogen)<br/>Article management platform with JWT auth and nested comments | 185 automated tests | Completed |

---

## Publications

| Title | Venue | Year | Artifacts |
|---|---|---|---|
| [From Segmentation to Biomarker Quantification](https://doi.org/10.1016/j.knosys.2026.116681) | Knowledge-Based Systems | 2026 | [Code](https://github.com/Liamours/wbbs-biomarker-quantification), [Data](https://zenodo.org/records/21450443) |
| [Deep Learning-based Segmentation of Whole-body Bone Scan Images Using nnU-Netv2](https://doi.org/10.22266/ijies2026.0731.46) | International Journal of Intelligent Engineering and Systems | 2026 | [Code](https://github.com/Liamours/wbbs-nnunetv2), [Data](https://zenodo.org/records/20342310) |
| [Provider-Aware Contrastive Learning for Accommodation Quality Embeddings in Multi-Provider B2B Travel Platforms](https://ieeexplore.ieee.org/document/11664785) | ICoICT | 2026 | [Code](https://github.com/Liamours/icoict26-challenge-b2b_travel_platform) |
| Gated Mixture-of-Experts Fusion for Multimodal Deepfake Detection Under Mixed Manipulation Scenarios | ICoDSA | 2026 | [Code](https://github.com/Liamours/research-deepfake_classification) |
| [PACT: Compliance Reporting in PPE Detection Based on Pose-Anchored Body Region Assignment](https://ieeexplore.ieee.org/document/11666600) | ICERA | 2026 | [Code](https://github.com/Liamours/viskom-safety_equipment) |
| ScintiGround-38K: A Grounded Visual Question Answering Benchmark for Paired Anterior-Posterior Bone Scintigraphy | Journal of Imaging Informatics in Medicine | 2026 (accepted) | [Code](https://github.com/Liamours/wbbs-vlm-experiment), [Data](https://doi.org/10.5281/zenodo.23233757) |
| Does Hierarchy-Consistency Regularization Help Multi-Label Chest Radiograph Classification? Evidence from a Seven-Dataset Pooled Corpus | IBIOMED | 2026 | [Code](https://github.com/Liamours/research-cxr-hierarchical_classification) |
| Enabling Lesion-Level Bone Metastasis Classification from Bounding-Box Annotations in Whole-Body Bone Scintigraphy | Engineering Applications of Artificial Intelligence | 2026 (under review) | |
| [Deep Learning for Bird Identification Using Sound](https://ieeexplore.ieee.org/document/11233192) | ICITACEE | 2025 | |
| CS Unplugged: Box Sorting Game (e-book contributor) | Telkom University | 2025 | [Link](https://btp.telkomuniversity.ac.id/landing/ip/HCNA1501256149) |
| Mask Image of Whole-Body Bone Scan Image Dataset (co-inventor, 7th of 7) | Copyright EC002025027814, Indonesian Ministry of Law | 2025 | |
| Aplikasi Deteksi Penyebaran Kanker pada Citra Sidik Tulang (co-inventor, 5th of 11) | Copyright EC002025129592, Indonesian Ministry of Law | 2025 | |

---

## Stack

![languages](https://img.shields.io/badge/languages-111111?style=flat-square)
![Python](https://img.shields.io/badge/Python-1A1A1A?style=flat-square&logo=python&logoColor=3776AB)
![C++](https://img.shields.io/badge/C++-1A1A1A?style=flat-square&logo=cplusplus&logoColor=00599C)
![Go](https://img.shields.io/badge/Go-1A1A1A?style=flat-square&logo=go&logoColor=00ADD8)
![TypeScript](https://img.shields.io/badge/TypeScript-1A1A1A?style=flat-square&logo=typescript&logoColor=3178C6)
![Rust](https://img.shields.io/badge/Rust-1A1A1A?style=flat-square&logo=rust&logoColor=DEA584)

![deep learning](https://img.shields.io/badge/deep%20learning-111111?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-1A1A1A?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1A1A1A?style=flat-square&logo=tensorflow&logoColor=FF6F00)
![Hugging Face](https://img.shields.io/badge/Transformers-1A1A1A?style=flat-square&logo=huggingface&logoColor=FFD21E)
![OpenCV](https://img.shields.io/badge/OpenCV-1A1A1A?style=flat-square&logo=opencv&logoColor=5C3EE8)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1A1A1A?style=flat-square&logo=scikitlearn&logoColor=F7931E)

![engineering](https://img.shields.io/badge/engineering-111111?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-1A1A1A?style=flat-square&logo=docker&logoColor=2496ED)
![FastAPI](https://img.shields.io/badge/FastAPI-1A1A1A?style=flat-square&logo=fastapi&logoColor=009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1A1A1A?style=flat-square&logo=postgresql&logoColor=4169E1)
![React](https://img.shields.io/badge/React-1A1A1A?style=flat-square&logo=react&logoColor=61DAFB)
![Vue](https://img.shields.io/badge/Vue-1A1A1A?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![Tauri](https://img.shields.io/badge/Tauri-1A1A1A?style=flat-square&logo=tauri&logoColor=FFC131)
![SQLite](https://img.shields.io/badge/SQLite-1A1A1A?style=flat-square&logo=sqlite&logoColor=003B57)
![Podman](https://img.shields.io/badge/Podman-1A1A1A?style=flat-square&logo=podman&logoColor=892CA0)
![Ollama](https://img.shields.io/badge/Ollama-1A1A1A?style=flat-square&logo=ollama&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-1A1A1A?style=flat-square&logo=mongodb&logoColor=47A248)
![pytest](https://img.shields.io/badge/pytest-1A1A1A?style=flat-square&logo=pytest&logoColor=0A9EDC)

**Models** nnU-Net v2, BiomedCLIP, VideoMAE, Whisper, BirdNET, DenseNet121, YOLO11, PSPNet, SAM, MedSAM, Llama, XGBoost, LightGBM

**Tooling** MediaPipe, librosa, Docling, Conda, LaTeX, Zotero, Parsifal

---

<details>
<summary>Awards, teaching, service, certifications</summary>

**Awards**

| Award | Event | Year |
|---|---|---|
| 2nd place, team leader | GEMASTIK 2026, Scientific Paper Division, national final ([code](https://github.com/ferrets-forecasters/deepfake-reliable-detection)) | 2026 |
| 1st place | Travlr Data Challenge | 2026 |
| Best Proposal Honorable Mention, team leader | ADIKARA, School of Computing, Telkom University | 2024 |
| National qualifier, D3/D4/S1 category, one of 40 teams | Samsung Solve for Tomorrow | 2025 |
| Finalist, national pitching round | BRIN AIDeaNation | 2026 |
| Top 25 | Data Slayer 2.0 Data Science Competition | 2025 |
| 3rd place | CCI Summit Kaggle Data Research Competition | 2024 |

**Experience**

| Role | Organization | Period |
|---|---|---|
| Research Assistant, Multi-Task CXR Foundation Model | Telkom University | 2026 to present |
| Dashboard Automation Specialist | CoE BHT, Telkom University | June 2026 to October 2026 |
| AI Engineer Intern | Bandung Techno Park, Trans Track | March 2025 to June 2026 |
| Data Scientist Intern | HUMIC Engineering, Telkom University | April 2026 to June 2026 |
| Research Assistant, Bird Sound Identification | Telkom University | November 2024 to December 2025 |
| Research Assistant, Whole-Body Bone Scintigraphy | Telkom University | August 2024 to February 2025 |
| Member, Data Research Division | Central Computer Improvement (CCI), Telkom University | August 2023 to May 2024 |

**Teaching**

| Role | Course | Period |
|---|---|---|
| Assistant Lecturer | Programming and Algorithms II | February 2025 to June 2025 |
| Assistant Lecturer | Calculus I | September 2024 to January 2025 |
| Study Group Coordinator | AI Lab, Telkom University | June 2025 to February 2026 |

**Service**

| Role | Organization | Period |
|---|---|---|
| Paper Reviewer and Room Coordinator | ICoICT 2024 | 2024 |
| Staff, Research and Development | IEEE Student Branch, Telkom University | January 2025 to January 2026 |
| Registration Committee | Bebras, Telkom University Bureau | November 2025 to January 2026 |
| Education Volunteer | Bebras, Telkom University | September 2024 to November 2024 |

**Certifications**

| Certification | Issuer | Date |
|---|---|---|
| Azure AI Fundamentals | Microsoft | March 2026 |
| Google AI Professional Certificate | Google (Coursera) | October 2026 |
| Google Data Analysis with Python Specialization | Google (Coursera) | October 2026 |

**Language tests**

| Test | Score | Date |
|---|---|---|
| English Proficiency Test (EPrT) | 577 / 677 | August 2023 |
| English Communication Competence Test (ECCT) | 3.75 / 4.0 | February 2024 |

</details>
