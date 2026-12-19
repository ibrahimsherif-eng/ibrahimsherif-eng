# Ibrahim Sherif

**AI engineering student · AI and software development**

I build applications that turn model outputs into something people can use and question. My work spans computer vision, Arabic and English language processing, and software engineering, from preparing data and evaluating models to building APIs and interactive interfaces.

<a id="featured-work"></a>

## Featured projects

### [KEMET — AI-powered museum guide](https://github.com/ibrahimsherif-eng/KEMET)

A museum visitor may have a photograph but no name for the object. I built KEMET to let visitors explore Egyptian heritage through a gallery, a photo or a spoken question in Arabic or English.

[![KEMET’s photo identification dialog in the public source edition](docs/assets/kemet-identify.png)](https://github.com/ibrahimsherif-eng/KEMET#interface-tour)

*The upload screen in the public build. The collection, detector weights and 3D avatar are supplied separately.*

I connected CPU-based YOLO detection to a FastAPI service that distinguishes detections from visual references. The language pipeline keeps the selected object in context, ranks passages with TF-IDF or optional embeddings, and can pass retrieved evidence to Gemini. Speech input, synthesized replies and a shared action schema connect the guide to a React Three Fiber scene.

**Python · OpenCV · FastAPI · React · TypeScript · Three.js**

[Architecture](https://github.com/ibrahimsherif-eng/KEMET#architecture) · [Detection results and limitations](https://github.com/ibrahimsherif-eng/KEMET#detector-evaluation)

### [Building Crack Classification — ANN](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN)

Our academic team compared a feedforward network, a row-sequence LSTM, a CNN trained from scratch and a pretrained ResNet18. We wanted to know how often each model detected a crack, especially when most images showed no damage.

[![Shared test results comparing accuracy and cracked recall for all four networks](docs/assets/crack-results.svg)](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN#four-model-comparison)

*On 14,414 test images, ResNet18 achieved the highest accuracy and cracked recall. The gap between the two bars shows why we reported both measures.*

**My contribution** was preprocessing, Incremental PCA, training the FFNN and evaluating the models. I reduced each grayscale image from 16,384 values to 64 components. My network detected 3,041 of 4,273 cracks, with **71.17% cracked recall** and **88.10% accuracy** in the shared comparison.

**PyTorch · torchvision · scikit-learn · NumPy**

[My FFNN implementation and error analysis](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN/blob/main/docs/FFNN.md)

### [House Price Prediction](https://github.com/ibrahimsherif-eng/house-price-prediction)

Property listings mix price units, area descriptions and categorical values. I built a regression workflow that cleans these fields, compares three estimators and serves a fitted preprocessing pipeline behind a validated API. The React client collects the same eleven inputs the pipeline expects.

<details>
<summary>View the random forest’s held-out predictions</summary>

![Actual versus predicted prices in lakhs for the random forest](docs/assets/house-holdout.png)

*Each point is a test listing. The random forest recorded R² of 0.8958. Some higher-priced properties fall well below the diagonal, where the estimate is lower than the observed price.*

</details>

**pandas · scikit-learn · FastAPI · React · TypeScript**

[Model comparison](https://github.com/ibrahimsherif-eng/house-price-prediction#model-comparison)

### [AI Search Racing Visualizer](https://github.com/ibrahimsherif-eng/ai-search-algorithm-racing-visualizer)

Two algorithms can reach the same goal after exploring very different parts of a maze. I built a desktop tool that exposes search events through Python generators and animates them side by side. The tree and sliding-puzzle views let students investigate how the choice of state representation changes the search.

<details>
<summary>See a maze race in the desktop application</summary>

![Two side-by-side maze searches showing different explored regions](docs/assets/search-race.jpg)

*The boards share the same layout. Compare the visited region with the final path.*

</details>

**Python · PyQt5 · Graph search**

[How the comparison works](https://github.com/ibrahimsherif-eng/ai-search-algorithm-racing-visualizer#what-the-race-measures)

## About me

I study artificial intelligence through implementation. In my [machine learning notebooks](https://github.com/ibrahimsherif-eng/ML-Study), I wrote gradient descent and backpropagation in NumPy and compared my results with scikit-learn. Moving from those exercises to PyTorch taught me to track what changes between experiments, from the training split and feature extraction to checkpoint selection.

I’m particularly interested in what happens after a model makes a prediction. In KEMET, a visual match can help select a record, but historical claims need their own evidence. In crack classification, inspecting missed detections changed how I interpreted accuracy. Both projects shaped how I design software, including what an API returns, which errors it exposes and how the interface communicates uncertainty.

## Technical skills

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-B73A20?logo=pytorch&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-00796B?logo=fastapi&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)

| Area | What I use it for |
| --- | --- |
| Machine learning | Feature engineering, pipelines, PCA, cross-validation and error analysis with pandas, NumPy and scikit-learn |
| Deep learning and vision | PyTorch training, image transforms, CPU inference and OpenCV image processing |
| NLP and retrieval | Bilingual text normalization, TF-IDF, sentence embeddings, retrieval-augmented generation and Gemini integration |
| Software engineering | Python APIs, Pydantic schemas, JavaScript and TypeScript clients, React, desktop Qt applications and SQLite |
| Development and testing | Git, GitHub, Jupyter, pytest and Vitest |

## Engineering interests

I want to build multimodal tools for education and cultural heritage. One question I keep returning to is how a system should respond when a photograph is unfamiliar, a source is missing or someone changes languages midway through a conversation.

## GitHub statistics

**9 public repositories** as of 19 December 2026, including this profile.

[Live contribution calendar](https://github.com/ibrahimsherif-eng#js-contribution-activity) · [Public repositories](https://github.com/ibrahimsherif-eng?tab=repositories) · [KEMET commit history](https://github.com/ibrahimsherif-eng/KEMET/commits/main/)

## Contact

[Connect with me on LinkedIn](https://www.linkedin.com/in/ibrahim-sherif-eng/)
