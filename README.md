# Awesome-Synthetic-Data-Generation

<<<<<<< HEAD
=======
<p align="center">
  <img src="assets/banner.svg" alt="Awesome Synthetic Data Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><a href="https://github.com/ishandutta2007/Awesome-Synthetic-Data-Generation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Synthetic-Data-Generation?style=flat-square" alt="GitHub Stars"/></a><a href="LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Synthetic-Data-Generation?style=flat-square" alt="License"/></a><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🔮 Synthetic Data Generation: Evolution, Variants, Types, & Applications

> **SEO Optimization Note:** This repository is a curated collection of resources, papers, and architectures on **Synthetic Data Generation**, deep learning generative models (GANs, VAEs, Diffusion), privacy-hardened data (Differential Privacy), Sim-to-Real simulations, and self-correcting verifier loops for training frontier Large Language Models (LLMs).

Synthetic Data Generation is the algorithmic curation of artificial data that mirrors the statistical properties, mathematical relationships, and structural configurations of real-world datasets. In modern artificial intelligence and data engineering, synthetic generation has evolved from basic rule-based tabular randomization to a primary pillar of frontier model training. As AI development encounters the "Data Wall"—the imminent exhaustion of high-quality, human-written internet text—synthetic data bridges the gap by producing massive, scalable, privacy-sovereign, and structurally flawless data matrices to train, align, and verify deep learning systems.

---

## ⏳ 1. The Chronological Evolution

The technical progression of artificial data generation has transitioned from rigid heuristic samplers to generative deep learning distributions, moving toward structured self-correcting reasoning loops backed by digital verifiers.

```mermaid
flowchart LR
    A["Statistical & Rule-Based Samplers<br/>(Rigid Mock Columns / Noise Injection)"]
    --> B["Generative Adversarial Nets (GANs, 2014)<br/>(Deep Latent Space Tabular & Pixel Maps)"]
    --> C["Self-Instruct & Verifier Loops (2024+)<br/>(Automated Code/Math Reinforcement Alignment)"]
```

| Era / Concept | Core Details | Year First Used | First Paper / Reference |
| :--- | :--- | :--- | :--- |
| [**The Statistical & Heuristic Era (Traditional Data Mocking)**](details/statistical_heuristic_era.md) | *Concept:* The structural baseline. Early frameworks relied on fixed mathematical rules, random noise injection, and parametric statistical distributions (e.g., Gaussian or Poisson processes) to generate synthetic rows. Databases used tools to output random names, sequential phone numbers, or mock financial transactions matching a set schema.<br/><br/>*Limitation:* Lacked deep semantic context and complex cross-variable dependencies. The generated variables looked realistic in isolation but failed to capture the non-linear, hidden interactions present in real human systems. | 1993 | [Discussion: Statistical Disclosure Limitation](https://www.scb.se/contentassets/ca21edb41a0d40ea8c27ab6f6424564c/discussion-statistical-disclosure-limitation.pdf) |
| [**The Deep Generative & Adversarial Era (GAN / VAE / Diffusion, ~2014–2023)**](details/deep_generative_adversarial_era.md) | *Concept:* Unlocked by deep learning. Models like **Generative Adversarial Networks (GANs)** and Variational Autoencoders (VAEs) learned to map continuous data distributions into compact, low-dimensional vector spaces. This era specialized in synthesizing highly realistic tabular records (e.g., fake medical charts) and high-fidelity pixel grids (e.g., generating realistic human faces or synthetic scene backgrounds via early Diffusion models).<br/><br/>*Limitation:* Highly susceptible to mode collapse (repeating identical data rows) and unable to generate abstract multi-step reasoning steps or structured logical syntax natively. | 2014 | [Generative Adversarial Nets](https://arxiv.org/abs/1406.2661) |
| [**The Self-Correction & Verifier-Loop Era (~2024–Present)**](details/self_correction_verifier_loop_era.md) | *Concept:* The current modern state-of-the-art paradigm driving frontier models. It shifts away from unguided generative text dumps toward closed feedback loops using **Self-Instruct** and **Scalable Oversight** frameworks. Massive frontier models generate multi-step logical paths (reasoning traces, programming scripts, mathematical proofs), which are continuously checked by external, deterministic rules—such as sandboxed code compilers or interactive theorem provers (ITPs)—keeping only the provably correct examples. | 2022 | [STaR: Bootstrapping Reasoning with Reasoning](https://arxiv.org/abs/2203.14465) |

---

## 📊 2. Core Functional & Data-Type Variants

Synthetic Data Generation methodologies are strictly categorized based on the underlying data modality and the explicit target behavior of the curation pipeline.

| Modality / Variant | Mechanism | Year First Used | First Paper / Reference |
| :--- | :--- | :--- | :--- |
| [**Tabular Synthetic Data**](details/tabular_synthetic_data.md) | Replicates structural relational databases (e.g., banking logs, healthcare patient metrics). It models joint probability fields across columns, ensuring that the synthesized dataset retains identical correlation coefficients and statistical anomalies without containing real-world user identification. | 2019 | [Modeling Tabular data using Conditional GAN](https://arxiv.org/abs/1907.00503) |
| [**Textual Instruction & Reasoning Data (SFT/RL Cold Start)**](details/textual_instruction_reasoning_data.md) | Uses advanced frontier LLMs to synthesize thousands of distinct prompt-response scenarios. Variants like **Back-Translation** take structured, formal code and generate conversational human explanations for them, building large-scale, flawless parallel training corpuses. | 2022 | [Self-Instruct: Aligning Language Models with Self-Generated Instructions](https://arxiv.org/abs/2212.10560) |
| [**Visual & Spatio-Temporal Data (Simulation-to-Real)**](details/visual_spatio_temporal_data.md) | Employs high-fidelity 3D rendering engines (such as Unreal Engine or NVIDIA Isaac Sim) paired with Diffusion Transformers (DiTs). It synthesizes photorealistic visual fields, continuous vehicle driving videos, or physical robotic kinetic interactions to train computer vision models. | 2017 | [Domain Randomization for Transferring Deep Neural Networks from Simulation to Real](https://arxiv.org/abs/1703.06907) |
| [**Privacy-Hardened Synthetic Data**](details/privacy_hardened_synthetic_data.md) | Infuses mathematical **Differential Privacy (DP)** metrics during the generative training loop, adding controlled noise to guarantee that an adversary cannot reverse-engineer or re-identify a physical individual from the synthesized matrix. | 2006 | [Calibrating Noise to Sensitivity in Private Data Analysis](https://people.csail.mit.edu/asmith/PS/sensitivity-tcc.pdf) |

---

## 🏗️ 3. High-Capacity Architectural & Generation Paradigms

To scale up data quality past standard text-dump thresholds, enterprise orchestration layers deploy specialized multi-step generation pipelines.

| Paradigm | Pipeline | Year First Used | First Paper / Reference |
| :--- | :--- | :--- | :--- |
| [**Self-Instruct Frameworks (Prompt Expansion)**](details/self_instruct_frameworks.md) | A bootstrapping technique. A model is seeded with a tiny pool of highly pristine, human-vetted instruction examples. The model recursively prompts itself to invent thousands of novel variations, alternative problem states, and edge-case tasks, expanding its own training pool exponentially. | 2022 | [Self-Instruct: Aligning Language Models with Self-Generated Instructions](https://arxiv.org/abs/2212.10560) |
| [**Process-Supervised Synthetics (PRM Generators)**](details/process_supervised_synthetics.md) | Focuses on "thinking blocks." The generation engine does not just output a raw answer; it outputs a detailed, verbose multi-step reasoning trace. Each step is individually validated by a process-supervised reward model or a step-level verifier to weed out logical hallucinations early. | 2023 | [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) |
| [**LLM-as-a-Judge Curation Filters**](details/llm_as_a_judge_curation_filters.md) | Uses an ultra-large frontier model exclusively as a qualitative critic. A smaller model generates thousands of synthetic paragraphs, and the Judge model scores them against strict grading rubrics (e.g., logical clarity, structural formatting, fact-checking boundaries), instantly purging low-quality rows. | 2023 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) |

---

## ⚙️ 4. Production Engineering Challenges & Mitigations

Deploying synthetic data generation loops at industrial scales introduces critical semantic drift vulnerabilities and computational barriers.

| Challenge | Problem & Mitigation | Year First Used | First Paper / Reference |
| :--- | :--- | :--- | :--- |
| [**The Model Collapse and Semantic Drift Threat**](details/model_collapse_semantic_drift_threat.md) | *The Problem:* If a model is trained recursively on unverified synthetic data generated by its predecessors (e.g., Model $N$ trained on data from Model $N-1$), the underlying statistical distribution degrades over generations. The model amplifies early minor errors, resulting in **Model Collapse**—where the network outputs repetitive gibberish or experiences a severe drop in data diversity.<br/><br/>*Mitigation:* Implementing a **"Less is More" strict verification paradigm**, injecting real-world anchor datasets at fixed intervals, and using automated programmatic filters (like code compilers or compilers) to guarantee absolute data validity before fine-tuning. | 2023 | [The Curse of Recursion: Training on Generated Data Makes Models Forget](https://arxiv.org/abs/2305.17493) |
| [**The High Token Cost and Infrastructure Overhead**](details/high_token_cost_infrastructure_overhead.md) | *The Problem:* Generating millions of high-quality, long-form multi-step reasoning traces using cloud APIs consumes massive token budgets and generates intense server processing latency, slowing down MLOps scaling cycles.<br/><br/>*Mitigation:* Deploying highly optimized **Inference Serving Engines (vLLM / Speculative Decoding)** running compact, distilled open-weights models specifically fine-tuned for high-speed, structural synthetic text production. | 2022 | [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17191) |

---

## 🚀 5. Frontier Real-World AI Applications

| Application | Description & Details | Year First Used | First Paper / Reference |
| :--- | :--- | :--- | :--- |
| [**Pre-Training & Post-Training Alignment of Frontier LLMs**](details/pre_post_training_alignment_frontier_llms.md) | Serves as the critical baseline infrastructure enabling models to break past human data scarcity barriers. Advanced reasoning models are fine-tuned using millions of synthetically generated mathematical proofs, Python execution paths, and self-correction code traces to build System 2 cognitive processing capabilities natively. | 2022 | [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) |
| [**Sim-to-Real Perception Training for Autonomous Vehicle Fleets**](details/sim_to_real_perception_training_autonomous_vehicles.md) | Generates rare, safety-critical driving scenarios that are practically impossible to collect safely in the physical world (e.g., a child running out from behind a parked truck during a blinding snowstorm at midnight). High-fidelity video synthesis and 3D physics simulators generate thousands of these edge cases to train autonomous vehicle vision arrays robustly. | 2016 | [Virtual Worlds as a Source of Simulation Data for Multi-Object Tracking](https://arxiv.org/abs/1603.02901) |
| [**Privacy-Compliant Medical Diagnostic Research**](details/privacy_compliant_medical_diagnostic_research.md) | Synthesizes patient health databases, genomic sequencing arrays, and electronic health records (EHR). Synthetic generation engines output realistic clinical charts that preserve exact disease-symptom correlation metrics perfectly, letting cross-institutional researchers train diagnostic networks without violating strict patient privacy laws like HIPAA or GDPR. | 2017 | [Generating Multi-label Discrete Patient Records using Generative Adversarial Networks](https://arxiv.org/abs/1703.01229) |

##  Star History
<div align="center">
<a href="https://www.star-history.com/?repos=ishandutta2007%2FAwesome-Synthetic-Data-Generation&type=date&legend=bottom-right">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Synthetic-Data-Generation&type=date&theme=dark&legend=bottom-right" />
<source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Synthetic-Data-Generation&type=date&legend=bottom-right" />
<img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Synthetic-Data-Generation&type=date&legend=bottom-right" />
</picture>
</a>
</div>

>>>>>>> 57dc8a5204cd2a017370a55fc90cac1774a74690
# Top Synthetic Data Generation Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Privacy-Preserving Tabular Data, Synthetic Text & LLM Datasets, 3D/Computer Vision Simulation, Differential Privacy & Database Subsetting*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Synthetic Data Generation**. These tools generate statistically representative, privacy-compliant synthetic datasets across tabular records, relational databases, time-series logs, LLM instruction corpora, and 3D computer vision scenes—enabling safe AI training, QA testing, and cross-border data sharing without exposing PII.

**Examples** include Palantir Synthetic Data Generation, Mostly AI, Gretel.ai, Tonic.ai, Hazy, Synthesis AI, Parallel Domain, Rendered.ai, Datagen, and YData (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for synthetic tabular & relational data generators, differential privacy frameworks, synthetic LLM/RAG dataset pipelines, 3D photorealistic simulation engines, and realistic fake/mock data libraries — ideal for AI/ML engineers, data privacy officers, QA architects, and computer vision researchers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Synthetic Data Generation & AIP)](https://palantir.com)**  
  Enterprise data and AI platform enabling teams to generate realistic synthetic datasets, simulate operational scenarios, and test Ontology workflows safely without production PII.

- **[Mostly AI](https://mostly.ai)**  
  Enterprise synthetic data platform specializing in high-accuracy, privacy-safe tabular and multi-table relational synthetic data generation with differential privacy guarantees.

- **[Gretel.ai](https://gretel.ai)**  
  Developer-first synthetic data platform offering APIs and foundation models for generating tabular, time-series, and synthetic LLM/text datasets with built-in privacy filters.

- **[Tonic.ai](https://tonic.ai)**  
  Data mimicking and synthetic data platform for developers and AI teams, providing relational database de-identification, subsetting, and LLM test data generation.

- **[Hazy (by SAS)](https://sas.com)**  
  Enterprise synthetic data technology (acquired by SAS) built for financial services and regulated industries to generate statistically faithful, compliant tabular datasets.

- **[Synthesis AI](https://synthesis.ai)**  
  Synthetic data platform combining generative AI and VFX pipelines to produce photorealistic human-centric 3D datasets for computer vision models.

- **[Parallel Domain](https://paralleldomain.com)**  
  Synthetic data generation platform creating sensor-accurate 3D simulated worlds, LiDAR, and camera datasets for autonomous vehicles, drones, and robotics.

- **[Rendered.ai](https://rendered.ai)**  
  Platform-as-a-Service for physics-based synthetic data generation tailored to satellite imagery, SAR, medical imaging, and industrial computer vision.

- **[Datagen](https://datagen.tech)**  
  Self-service synthetic data platform generating controllable, high-variance 3D human faces, bodies, and indoor scenes for vision AI training.

- **[YData (YData Fabric)](https://ydata.ai)**  
  Data-centric AI platform uniting data quality profiling with privacy-preserving tabular and time-series synthetic data generation.

## Open-Source GitHub Projects

- **[SDV (Synthetic Data Vault)](https://github.com)**  
  Leading open-source Python ecosystem (CTGAN, TVAE, GaussianCopula, HMA) for generating single-table, multi-table relational, and sequential synthetic data.

- **[YData Synthetic](https://github.com)**  
  Open-source library offering deep generative models (WGAN-GP, DoppelGANger, TimeGAN, CTGAN) for synthesizing tabular and multivariate time-series data.

- **[SynthCity](https://github.com)**  
  Comprehensive open-source library from the van der Schaar Lab benchmarking and generating synthetic tabular, time-series, and survival datasets with fairness and privacy metrics.

- **[Gretel Synthetics](https://github.com)**  
  Open-source Python package for generating privacy-preserving structured and unstructured text datasets using differential privacy and deep generative models.

- **[MOSTLY AI Synthetic Data SDK (`mostlyai`)](https://github.com)**  
  Open-source Python SDK for local, air-gapped generation of high-fidelity single-table and multi-table synthetic data with built-in quality assurance reports.

- **[SmartNoise (OpenDP / Microsoft)](https://github.com)**  
  Open-source differential privacy toolkit featuring differentially private synthetic data generators (MWEM, DP-CTGAN, PATE-CTGAN) for mathematically provable privacy.

- **[Distilabel (Argilla)](https://github.com)**  
  Open-source AI feedback and synthetic data framework for generating, curating, and scoring high-quality LLM instruction, preference (DPO), and RAG datasets.

- **[Bonito](https://github.com)**  
  Open-source library and model family for converting unannotated enterprise documents and raw text into task-specific synthetic instruction-tuning datasets.

- **[DataDreamer](https://github.com)**  
  Open-source Python library for prompting, chaining, and generating reproducible synthetic datasets and fine-tuning workflows with LLMs.

- **[NeMo Curator (NVIDIA)](https://github.com)**  
  Scalable open-source GPU-accelerated data curation and synthetic data generation toolkit for preparing large-scale pretraining and fine-tuning LLM corpora.

- **[BlenderProc](https://github.com)**  
  Modular open-source procedural Blender pipeline for generating photorealistic synthetic RGB, depth, normal, and segmentation datasets for computer vision.

- **[Kubric (Google Research)](https://github.com)**  
  Open-source Python framework interfacing with PyBullet and Blender to generate photorealistic multi-object video and 3D scene datasets with dense ground-truth annotations.

- **[CARLA](https://github.com)**  
  Leading open-source autonomous driving simulator providing realistic urban environments, weather control, and synthetic camera/LiDAR/radar sensor streams.

- **[AirSim (Colosseum)](https://github.com)**  
  Open-source simulator for drones, autonomous vehicles, and robotics built on Unreal Engine to capture synthetic multi-sensor telemetry and imagery.

- **[Unity Perception](https://github.com)**  
  Open-source Unity toolkit enabling domain randomization and automated ground-truth labeling (2D/3D bounding boxes, semantic segmentation) for synthetic vision data.

- **[Faker](https://github.com)**  
  Ubiquitous open-source Python library (with ports in JS, Ruby, PHP, Java, and Go) for generating localized realistic names, addresses, credit cards, and mock database records.

- **[Mimesis](https://github.com)**  
  High-performance open-source Python fake data generator supporting 30+ locales and structured schemas for fast test-database seeding.

- **[Synthea](https://github.com)**  
  Open-source synthetic patient population simulator generating realistic, longitudinal electronic health records (FHIR, C-CDA, CSV) without exposing real patient PHI.

- **[Synner / Datanomicon / Neosync](https://github.com)**  
  Open-source developer-first data anonymization and synthetic data orchestration platform for seeding staging databases and CI/CD pipelines safely.

- **[Greenmask](https://github.com)**  
  Open-source PostgreSQL database anonymization, subsetting, and synthetic data generation utility ensuring referential integrity for non-production environments.

### Additional Strong Open-Source Options

- **[Ragas (Synthetic Testset Generation)](https://github.com)** for automatically generating diverse, multi-hop synthetic question-answer evaluation datasets from documents for RAG pipelines.
- **[DeepEval (Synthesizer)](https://github.com)** for open-source LLM evaluation featuring synthetic goldens generation with controllable evolution and context grounding.
- **[AugLy (Meta)](https://github.com)** for multi-modal data augmentation across audio, image, text, and video to expand robustness training datasets.
- **[Albumentations](https://github.com)** for fast, flexible open-source image augmentation pipelines generating synthetic visual variations for computer vision.
- **[PostgreSQL Anonymizer](https://gitlab.com)** for declarative dynamic masking, fake data substitution, and static anonymization directly inside PostgreSQL.

**Frameworks for building custom systems**: Combine **SDV** or **SynthCity** (privacy-preserving tabular & time-series synthesis), **SmartNoise** (differential privacy guarantees), **Distilabel + Ragas** (synthetic LLM & RAG evaluation datasets), **BlenderProc** (3D computer vision synthesis), and **Neosync** (staging database anonymization & subsetting) for a complete open-source Synthetic Data Generation ecosystem.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
