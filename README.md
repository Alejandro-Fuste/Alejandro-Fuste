<img src='./banner.png' alt='banner'>


<!-- ### AI & Computer Vision Engineer | Research Engineer -->

### M.S. in Computer Vision — University of Central Florida

**Video Understanding · Applied Machine Learning · Research Engineering**

[LinkedIn](https://www.linkedin.com/in/alejandro-fuste) ·
[Email](mailto:afuste7@gmail.com) ·
[Research Showcase](https://github.com/Alejandro-Fuste/AmericanFootballDataset)

---

## About Me

I am an AI and Computer Vision Engineer with a master's degree in
Computer Vision and a professional background in software engineering
and automation.

My work focuses on developing computer vision systems for video
understanding, object detection, multi-object tracking, human action
recognition, and multimodal AI.

I am currently leading independent research through Film Breakdown AI,
developing computer vision models, scalable annotation pipelines, and
structured research datasets for fine-grained video understanding.

I am particularly interested in bridging computer vision research
with reliable, scalable software systems.

---

## Featured Research — Film Breakdown AI

### AmericanFootballDataset v1.0

A spatiotemporal video understanding dataset developed to support
fine-grained human action recognition, multi-object tracking,
player-role recognition, and play understanding in American football.

| Video–Annotation Pairs | Play Classes | Action Labels | Event/Outcome Labels |
| :---: | :---: | :---: | :---: |
| **4,080** | **32** | **72** | **9** |

### Research Showcase

| Run — Counter | Pass — Hitch |
| :---: | :---: |
| [![Counter](https://raw.githubusercontent.com/Alejandro-Fuste/AmericanFootballDataset/main/assets/Counter_1.gif)](https://vimeo.com/1252793321) | [![Hitch](https://raw.githubusercontent.com/Alejandro-Fuste/AmericanFootballDataset/main/assets/Hitch_2.gif)](https://vimeo.com/1252793320) |
| Blocking coordination and ball-carrier actions | Receiver routes and passing actions |

[Explore the Dataset & Research Showcase](https://github.com/Alejandro-Fuste/AmericanFootballDataset)

*The full dataset is private. Public demonstrations illustrate
dataset annotations and do not represent autonomous end-to-end
model predictions.*

### Dataset Engineering Pipeline

```mermaid
flowchart TD
    A[Source Video] --> B[RT-DETR-X Detection]
    B --> C[BoT-SORT Tracking]
    C --> D[CVAT Tracking Annotations]
    E[Player Roles and Key Actions] --> F[Temporal Annotation Enrichment]
    D --> F
    F --> G[Structured JSON Annotations]
    G --> H[Validation and Quality Control]
    H --> I[Annotated Video Visualizations]
    H --> J[Video Understanding Research]
```

---

## Selected Engineering Projects

| Project | Description | Core Technologies |
| --- | --- | --- |
| [AmericanFootballDataset](https://github.com/Alejandro-Fuste/AmericanFootballDataset) | Research showcase for large-scale spatiotemporal football video understanding. | Dataset Engineering, CVAT, JSON |
| [Play-Annotation-Generator](https://github.com/Alejandro-Fuste/Play-Annotation-Generator) | Scalable annotation pipeline integrating tracking data, player roles, and sparse action labels into dense temporal annotations. | Python, Pytest, XML, JSON |
| [Football-Player-Tracker](https://github.com/Alejandro-Fuste/Football-Player-Tracker) | Object detection, multi-object tracking, MOT evaluation, and CVAT-compatible annotation exports. | RT-DETR-X, BoT-SORT, OpenCV |
| [Football-Position-Inference](https://github.com/Alejandro-Fuste/Football-Position-Inference) | Structured player-role inference using spatial geometry, action semantics, and constrained optimization. | Python, OR-Tools, CP-SAT |
| [Play-Visualizer](https://github.com/Alejandro-Fuste/Play-Visualizer) | Frame-aligned video visualization with tracking overlays, temporal actions, and automated batch rendering. | Python, OpenCV, FFmpeg |
| [AI Visual Agent](https://github.com/Alejandro-Fuste/AI-visual-agent) | Collaborative multimodal AI application for screen understanding and desktop workflow automation. | OmniParser, LLMs, FastAPI, React |

---

## Selected Technical Results

| Research / Engineering Area | Result |
| --- | --- |
| Multi-Object Tracking | 83.6% HOTA, 97.3% MOTA, and 98.5% IDF1 on a single football evaluation sequence |
| Automated Tracking Annotation | 72 seconds for a 390-frame clip, compared with a typical 35–45-minute manual bounding-box annotation workflow |
| Annotation Pipeline | 2.51-second median processing time across 2,009 clips |
| Dataset Processing | 10.7 million MOT records and 204,000 action segments across 2,116 audited clips |
| Software Validation | 220 pytest tests across 27 test files |
| Vision-Language Models | 87% top-1 accuracy and 0.87 macro-F1 with fine-tuned CLIP on a project-specific HAR evaluation set |

---

## Research Interests

- Video Understanding and Human Action Recognition
- Multi-Object Tracking and Object Detection
- Vision-Language and Multimodal Models
- Temporal and Spatiotemporal Action Localization
- Geometric Computer Vision and Spatial Reasoning
- Dataset Engineering and Model Evaluation
- Applied AI Systems

---

## Technical Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)

**Computer Vision & Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)

**Data & Video Engineering**

CVAT · Label Studio · FFmpeg · JSON · Pandas · NumPy

**Software Engineering**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react)
![Docker](https://img.shields.io/badge/Software%20Automation-475569?style=flat-square)

---

## Education

**University of Central Florida**

Master of Science in Computer Vision — May 2026

---

## Connect

I am open to professional opportunities and research collaborations
in artificial intelligence, computer vision, machine learning,
video understanding, and sports technology.

- [LinkedIn](https://www.linkedin.com/in/alejandro-fuste)
- [Email](mailto:afuste7@gmail.com)
- [Research Showcase](https://github.com/Alejandro-Fuste/AmericanFootballDataset)
