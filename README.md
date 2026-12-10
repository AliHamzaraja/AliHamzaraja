# Hi, I'm Ali Hamza 👋

### Software Engineer · M.S. Artificial Intelligence Candidate

I build machine learning models, explore language models, and develop software applications. Currently pursuing an **M.S. in Artificial Intelligence at the University of Michigan–Dearborn**, with expected graduation in **April 2027**.

My work spans **LLM fine-tuning, computer vision, trajectory forecasting, and distributed data processing**, supported by professional experience in software development and technical leadership.

[Portfolio](https://alihamzaa.com) · [LinkedIn](https://www.linkedin.com/in/ali-hamza-6411971a1/) · [Email](mailto:alihamzarajpoot88@gmail.com)

---

## About Me

- 🎓 M.S. in Artificial Intelligence, focused on Machine Learning
- 🧠 Project experience with **Llama fine-tuning, CNNs, LSTMs, and graph neural networks**
- 💻 Professional background in application development, API integration, debugging, and code reviews
- 🌱 Continuing to develop my skills in applied AI engineering and model evaluation
- 💼 Seeking **junior AI engineering, early-career machine learning, and internship opportunities**
- 📍 Based in **Woodhaven, Michigan, USA**
- 🇺🇸 U.S. permanent resident — no employment sponsorship required

---

## Featured AI Projects

### 🦙 Fine-Tuning Llama for Cyber Threat Intelligence

Fine-tuned **Llama 3.2 3B Instruct with QLoRA** to summarize published threat reports, extract indicators of compromise, and identify MITRE ATT&CK techniques.

- Served as **model training lead** in a graduate team project
- Trained with **340 training examples** and **81 validation examples**
- Selected the epoch-3 checkpoint based on validation loss
- Recorded **0.0806 validation loss** and **97.68% validation token accuracy**
- Generated responses for **84 matched held-out prompts per model** for comparative evaluation

> Validation token accuracy measures next-token prediction. It does not represent accuracy on complete threat-intelligence tasks.

`Llama 3.2` `QLoRA` `Supervised Fine-Tuning` `Cyber Threat Intelligence` `MITRE ATT&CK`

[View project →](https://alihamzaa.com/projects/cyber-threat-intelligence)

---

### 🚶 Trajectory Prediction with LSTMs and Graph Neural Networks

Compared a **constant-velocity baseline, LSTM, and spatiotemporal GNN** for motion forecasting on the Stanford Drone Dataset.

| Model | Average displacement error | Final displacement error |
|---|---:|---:|
| Constant velocity | 27.55 px | 58.00 px |
| LSTM | 25.97 px | 53.98 px |
| Spatiotemporal GNN | 25.73 px | 53.20 px |

- Evaluated performance on **12 held-out videos**
- Ran each learned model across **five runs**
- Tested a neighbor-edge ablation; the no-neighbor GNN achieved **25.21 px average error**, highlighting a limitation of the tested interaction model

`Python` `PyTorch` `LSTM` `GNN` `Trajectory Forecasting` `Ablation Studies`

[View project →](https://alihamzaa.com/projects/trajectory-prediction)

---

### 🔍 ConvNeXt vs. EfficientNet Deepfake Detection

Compared **ConvNeXt-Tiny and EfficientNetV2-S** using two-stage transfer learning on **190,335 labeled facial images**.

- Achieved **92.9% test accuracy** with ConvNeXt-Tiny
- Exceeded EfficientNetV2-S by **6.35 percentage points**
- Used **Grad-CAM** to investigate correct predictions and model errors

`Python` `PyTorch` `ConvNeXt` `EfficientNet` `Transfer Learning` `Grad-CAM`

[View project →](https://alihamzaa.com/projects/convnext-deepfake)

---

### 👕 MLP vs. CNN on Fashion-MNIST

Contributed to a comparative study of multilayer perceptrons and convolutional networks for clothing image classification.

- Tuned CNN achieved **92.14% mean test accuracy across five runs**
- Outperformed a parameter-matched MLP by **2.87 percentage points**
- Compared augmentation, calibration, robustness, and model complexity
- Augmentation reduced tuned-CNN calibration error from **4.18% to 0.94%**, with **92.12% test accuracy**

`PyTorch` `Fashion-MNIST` `MLP` `CNN` `Calibration` `Robustness`

[View project →](https://alihamzaa.com/projects/fashion-mnist) · [Repository →](https://github.com/Nabonita-Das/ece5831-2026-final-project)

---

### 📊 Scalable Market Basket Analysis

Built a distributed **PySpark FP-Growth pipeline** over **3.2M+ Instacart transactions** to discover purchasing associations.

- Performed data cleaning, basket transformation, and visualization
- Generated **797 frequent itemsets** and **436 high-confidence association rules**
- Recorded a maximum lift of **73.8×**
- Benchmarked scalability across increasing dataset fractions

`Python` `PySpark` `Apache Spark` `FP-Growth` `Data Processing`

[View project →](https://alihamzaa.com/projects/market-basket)

---

### 🧪 Deepfake Detection with CNN Attention

Compared **CNN, CNN+SE, and CNN+CBAM** architectures for classifying authentic and AI-generated facial images.

- Improved validation accuracy from **82.4% to 91.7%** with SE attention
- Reduced the train-validation gap from **8.2% to 2.1%** through targeted augmentation
- Evaluated precision, recall, F1-score, and confusion matrices

`TensorFlow` `Keras` `CNN` `SE Attention` `CBAM` `Model Evaluation`

[View project →](https://alihamzaa.com/projects/deepfake-detection)

---

## Software and Algorithm Projects

### 💰 FinTrack Financial Planner

Full-stack application for tracking expenses, budgets, and savings goals.

- Built with **React 19, Node.js, Express, PostgreSQL, and Prisma**
- Implemented **JWT authentication**
- Developed **15 documented REST endpoints**
- Added two-tier budget enforcement and Swagger documentation

`React` `Node.js` `Express` `PostgreSQL` `Prisma` `REST APIs`

[View project →](https://alihamzaa.com/projects/fintrack)

### ⚡ Charge-Aware EV Trip Planner

Implemented battery-constrained route planning using **Dijkstra’s algorithm and dynamic programming** across a 10-city road network.

`Python` `Algorithms` `Dynamic Programming` `Route Optimization`

[View project →](https://alihamzaa.com/projects/ev-trip-planner)

### 📓 Deep Learning Mini Projects

A collection of **13 coursework notebooks** covering NumPy neural networks, handwritten digit recognition, image classification, transfer learning, sentiment analysis, and regression.

`NumPy` `TensorFlow` `Keras` `Computer Vision` `NLP`

[View collection →](https://alihamzaa.com/projects/ece-5831-mini-projects)

---

## 🛠️ Technical Skills

| Area | Skills |
|---|---|
| **Programming** | Python, SQL, JavaScript, Dart |
| **LLMs and NLP** | Llama 3.2, supervised fine-tuning, QLoRA, text preprocessing, sentiment analysis |
| **Deep Learning** | PyTorch, TensorFlow/Keras, CNNs, MLPs, LSTMs, spatiotemporal GNNs, transfer learning |
| **Model Evaluation** | Precision, recall, F1-score, ablation studies, calibration, robustness, statistical significance testing, Grad-CAM |
| **Data Science** | Pandas, NumPy, Scikit-learn, exploratory data analysis, regression |
| **Data Engineering** | PySpark, Apache Spark, Hadoop, ETL pipelines, PostgreSQL |
| **Visualization** | Matplotlib, Seaborn |
| **Application Development** | React, Next.js, Node.js, Express, REST APIs, Prisma, Swagger/OpenAPI, Flutter |
| **Tools** | Git, GitHub, Docker, Linux/Bash, Google Colab, Jupyter, CI/CD |

---

## 💼 Professional Background

### Alright Tech Private Limited
**Software Engineering and Technical Leadership · Aug 2021 – Mar 2025**

Progressed from a Flutter developer internship through development, senior engineering, team leadership, and project management roles.

- Developed applications and integrated REST APIs and Firebase services
- Diagnosed defects, tested features, and improved maintainability
- Reviewed code and mentored developers
- Coordinated requirements, sprint work, releases, and client handoff with cross-functional teams

---

## 🎓 Education

**M.S. in Artificial Intelligence**  
University of Michigan–Dearborn · Dearborn, Michigan  
**Jan 2026 – Apr 2027 (Expected)**  
Concentration: Machine Learning

Relevant coursework: Deep Learning, Computational Learning, Artificial Intelligence, Big Data with Hadoop and Spark, Foundations of Information Security, and Design and Analysis of Algorithms.

**B.S. in Computer Science**  
Pir Mehr Ali Shah Arid Agriculture University · Rawalpindi, Pakistan  
**Sep 2019 – Jul 2023**

---

## 📜 Certifications

| Certificate | Provider | Completed | Credential |
|---|---|---|---|
| Exploratory Data Analysis for Machine Learning | IBM · Coursera | Nov 2026 | [Verify](https://coursera.org/verify/8J7RB44LU62S) |
| Introduction to AI | Google · Coursera | Oct 2026 | [Verify](https://coursera.org/verify/N0KW1IALWT2Y) |
| Data Science Foundations: Tools, Careers & Real-World Applications | IBM · Coursera | Aug 2026 | [Verify](https://coursera.org/verify/7BCJNE489TU6) |

### Digital Badges

- [Exploratory Data Analysis for Machine Learning](https://www.credly.com/badges/c54b52ce-9d4b-46ff-b6d3-65a11b17d79b/public_url)
- [Data Science Orientation](https://www.credly.com/badges/3f33c12b-8258-48c3-9910-3687a4eb50ca/public_url)

---

## 📫 Get in Touch

I'm interested in opportunities to contribute to AI applications, machine learning systems, and practical software products.

- **Portfolio:** [alihamzaa.com](https://alihamzaa.com)
- **LinkedIn:** [Ali Hamza](https://www.linkedin.com/in/ali-hamza-6411971a1/)
- **Email:** [alihamzarajpoot88@gmail.com](mailto:alihamzarajpoot88@gmail.com)
