![Ibrahim Sherif · AI engineering, machine learning, computer vision and language](docs/assets/cover.svg)

# Ibrahim Sherif

I’m an **AI engineering student and developer** building applications that connect machine learning to decisions people can inspect. I work across the stack, from cleaning a dataset and checking a baseline to designing the API and the screen where someone sees the result.

[Featured work](#featured-work) · [Technical background](#technical-background) · [Public activity](#public-activity) · [LinkedIn](https://www.linkedin.com/in/ibrahim-sherif-eng/)

## About me

I like problems where the interface can teach you something about the algorithm. In my search visualizer, I can watch two strategies find the same route while exploring different parts of a maze. In KEMET, a visitor can ask a follow-up question in Arabic or English, and the guide has to keep track of which object they mean.

My [machine learning notebooks](https://github.com/ibrahimsherif-eng/ML-Study) are where I work through the mathematics behind those systems. I’ve written gradient descent and backpropagation in NumPy, then compared implementations with scikit-learn. One result that stayed with me was a churn classifier that scored 85.55% accuracy while missing more than half of the customers who left. That’s why I look at the errors behind a score.

## Featured work

[![KEMET · Arabic and English AI museum guide](docs/assets/project-9.svg)](https://github.com/ibrahimsherif-eng/KEMET)

### [KEMET — AI-powered museum guide](https://github.com/ibrahimsherif-eng/KEMET)

How can a visitor explore an object when they don’t know its name? KEMET brings together three ways into a collection — a photograph, a question and a browsable gallery.

| Engineering problem | My approach |
| --- | --- |
| A photo may resemble more than one object | Keep YOLO detections separate from visual reference matches and show the evidence behind each candidate. |
| Follow-up questions often omit the object’s name | Retain the selected record, prioritize exact mentions and rank additional context with TF-IDF or optional embeddings. |
| An answer needs a traceable basis | Connect bilingual facts to registered sources, with local responses and optional Gemini retrieval-augmented generation. |
| Speech and graphics need to agree | Use a shared action schema between FastAPI and the React Three Fiber interface. |

[Interface tour](https://github.com/ibrahimsherif-eng/KEMET#interface-tour) · [Detector evaluation](https://github.com/ibrahimsherif-eng/KEMET#detector-evaluation) · [Run the source edition](https://github.com/ibrahimsherif-eng/KEMET#first-run)

The public checkout starts with an empty gallery. It excludes historical content, photographs, model weights and the avatar.

[![Building crack classification · Four neural network architectures](docs/assets/building-cracks.svg)](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN)

### [Building Crack Classification](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN)

In this collaborative academic project, we compared an FFNN, a row-sequence LSTM, a CNN trained from scratch and a pretrained ResNet18. **My contributions were data preprocessing, Incremental PCA, the feedforward network and model evaluation.**

I reduced each 128 × 128 grayscale image from 16,384 pixel values to 64 components and trained a three-hidden-layer PyTorch classifier. In the shared comparison, the FFNN achieved **88.10% accuracy** and detected **71.17% of cracks**. ResNet18 led the team comparison. I documented how many cracks each model missed and why that matters alongside overall accuracy.

[FFNN architecture and training](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN/blob/main/docs/FFNN.md) · [Four-model results](https://github.com/ibrahimsherif-eng/Building-Crack-Classification-ANN#four-model-comparison)

### More projects

| Applied machine learning | Algorithms and desktop software |
| --- | --- |
| [![House prices · supervised regression](docs/assets/project-3.svg)](https://github.com/ibrahimsherif-eng/house-price-prediction) **[House Price Prediction](https://github.com/ibrahimsherif-eng/house-price-prediction)** · A React form sends property details to FastAPI. I compared three regressors and carried the preprocessing pipeline into inference so column names and categories stay consistent. | [![Search racing · interactive graph search](docs/assets/project-0.svg)](https://github.com/ibrahimsherif-eng/ai-search-algorithm-racing-visualizer) **[AI Search Racing](https://github.com/ibrahimsherif-eng/ai-search-algorithm-racing-visualizer)** · A PyQt5 visualizer for comparing search strategies. Python generators expose visits and frontier changes as a maze or tree is explored. |
| [![Incident analysis · feature comparison](docs/assets/project-7.svg)](https://github.com/ibrahimsherif-eng/san-francisco-crime-classification) **[San Francisco Crime Classification](https://github.com/ibrahimsherif-eng/san-francisco-crime-classification)** · I tested the effect of PCA on four classifiers and examined class imbalance using confusion matrices. | [![Supermarket POS · inventory and checkout](docs/assets/project-8.svg)](https://github.com/ibrahimsherif-eng/supermarket-management-system) **[Supermarket Management](https://github.com/ibrahimsherif-eng/supermarket-management-system)** · A PySide6 desktop application connecting role-specific screens, a linked-list cart, undo operations and SQLite sales reporting. |

## Technical background

![Python, TypeScript, React, FastAPI, SQLite and Git](docs/assets/tools.svg)

| Area | Practical experience |
| --- | --- |
| Programming | Python for experiments, services and desktop tools. TypeScript and JavaScript for browser interactions. SQL for relational queries. |
| AI and machine learning | Classical search, feature engineering, scikit-learn pipelines, cross-validation, classification and regression. |
| Neural networks | PyTorch feedforward classification, NumPy forward and backward passes, mini-batch training, ReLU, scikit-learn MLPs and loss analysis. |
| Computer vision | OpenCV and Pillow image processing, YOLO integration, CPU inference and detection evaluation. |
| NLP and language models | Arabic and English text normalization, sparse TF-IDF, optional sentence embeddings, retrieval and Gemini integration. |
| Backend | FastAPI endpoints, Pydantic schemas, model loading, validation and client-facing error states. |
| Frontend | React, TypeScript, Vite, Three.js and React Three Fiber for interactive interfaces. |
| Data and storage | pandas, NumPy, SQLite, joins, feature transforms and aggregate reporting. |
| Development tools | Git and GitHub, Jupyter experiments, pytest, Vitest and generated action types. |

## Engineering interests

I want to keep building multimodal tools for cultural heritage and education. I’m especially interested in how an interface should respond when an image is unfamiliar, a source is missing or a visitor switches languages. I’d like to evaluate those situations with independent examples and make uncertainty visible at the point where someone uses the answer.

## Public activity

![Commit calendar showing 93 commits on 23 dates across eight public default branches through 19 December 2026](docs/assets/history.svg)

*Snapshot taken before this documentation revision. Each square counts commits by commit date across eight public default branches, including all contributors. GitHub applies its own rules to personal contributions.*

[Live GitHub contribution calendar](https://github.com/ibrahimsherif-eng#js-contribution-activity) · [Public repositories](https://github.com/ibrahimsherif-eng?tab=repositories) · [Connect on LinkedIn](https://www.linkedin.com/in/ibrahim-sherif-eng/)
