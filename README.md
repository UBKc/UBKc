# Hi, I'm Umut Boran Kaygün 👋

Computer engineering graduate (2026) from Türkiye, focused on **machine learning**, **computer vision** and **NLP**, and on bringing AI models onto real hardware.

- 🎓 Graduation project (team of two): **Dermatrix**, a skin disease pre-assessment system comparing 5 deep learning models
- 🏆 TEKNOFEST 2025 finalist, **13th in Türkiye** with an AI-assisted skin condition pre-detection app
- 💼 Computer vision intern at Ayvos (2026): people counting, pose estimation and retail video analytics
- 🔭 Building AI systems that run outside the notebook: APIs, Docker, ONNX / TensorRT, and embedded boards like Raspberry Pi
- 🌱 Currently improving my skills in deep learning, LLM fine-tuning, model optimization and clean software engineering
- 🔎 Looking for a computer engineering position

**If you only look at three projects**

- [Traffic Analysis System](https://github.com/UBKc/trafik-analiz-sistemi): detection, tracking, counting and an API, tested end to end in Docker
- [Turkish RAG QA with Small LLMs](https://github.com/UBKc/turkce-llm-soru-cevap): LoRA / QLoRA fine-tuning on a 4 GB laptop GPU
- [Dermatrix](https://github.com/UBKc/dermatrix): graduation project, 5 models compared on skin images

---

### 🧠 Computer Vision & Deep Learning

| Project | Description | Stack |
|---|---|---|
| [**Traffic Analysis System**](https://github.com/UBKc/trafik-analiz-sistemi) | End-to-end video pipeline on UA-DETRAC: YOLO11n fine-tuned on my own GPU (vehicle mAP50-95 0.561 → 0.604), BoT-SORT tracking (HOTA 68.1 on 40 test videos), line counting (1,627 vehicles counted vs 1,647 in the ground truth), homography speed estimation, wrong-way and red-light rules. Served with FastAPI and a Streamlit dashboard; the Docker image is built and tested in CI. | YOLO11 · BoT-SORT · FastAPI · Streamlit · Docker |
| [**Dermatrix**](https://github.com/UBKc/dermatrix) | Graduation project: compared 5 deep learning models on 20,195 skin images (EfficientNetB0 best at 97.87%), validated with Friedman/Nemenyi tests, explained with Grad-CAM, and fused with a 12-question symptom survey. | TensorFlow · PyTorch · Flask |
| [**Ayvos Internship – Retail Video Analytics**](https://github.com/UBKc/ayvos-staj-goruntu-isleme) | Computer vision internship code: people counting with tracking, pose-based standing / sitting / walking detection with duration logging, shop-window dwell time, checkout queue counting and table cleanliness monitoring. Faces are blurred in the checkout and table modules. | Python · YOLOv8 · OpenCV |
| [**Brain Tumor Detection on MRI**](https://github.com/UBKc/beyin-tumoru-tespiti) | YOLO11n trained on my own GPU, with the validation split grouped by patient where the file names carry an ID. On a held-out test set: mAP50 0.976, mAP50-95 0.708, 116 of 123 tumors found. A static INT8 ONNX version keeps accuracy at 3 MB and runs 2x faster than PyTorch on CPU. | YOLO11 · PyTorch · ONNX Runtime |
| [**Industrial Anomaly Detection**](https://github.com/UBKc/endustriyel-anomali-tespiti) | PatchCore implemented from scratch and run on all 15 MVTec AD categories, trained on defect-free images only. Mean image AUROC 0.988, pixel AUROC 0.979, about 20 ms per image on a laptop GPU. | PyTorch · scikit-learn |
| [**BioPredict – DeriTanı**](https://github.com/UBKc/biopredict-deritani) | Detection of 4 skin conditions from images (TEKNOFEST 2025 finalist). I was responsible for the AI side: dataset preparation, labeling, training and validation. | Python · YOLO |
| [**License Plate Recognition & Parking System**](https://github.com/UBKc/plaka-okuma-otopark) | Detects and reads Turkish license plates, matches each car's entry and exit, and calculates parking time and fee. Compared 3 OCR engines; fast-plate-ocr read all 50 real plate images correctly. | Python · YOLO · OpenCV · OCR |
| [**Crack Segmentation**](https://github.com/UBKc/catlak-segmentasyonu) | Pixel-level segmentation of concrete and wall cracks with YOLO11n-seg, trained on my own GPU (4,029 images). Test: pixel IoU 0.636, Dice 0.778, mask mAP50 0.591. Also estimates what share of the image is cracked. | YOLO11 · PyTorch · ONNX Runtime |
| [**Pneumonia Detection on Chest X-rays**](https://github.com/UBKc/zaturre-rontgen-siniflandirma) | ImageNet-pretrained ResNet18 fine-tuned on PneumoniaMNIST (224 px). Test AUROC 0.996; with a threshold chosen on the validation set, sensitivity 99.7% and specificity 88.5%. Temperature scaling, Grad-CAM and a second seed to show run-to-run variance. | PyTorch · torchvision · scikit-learn |
| [**Visual Odometry in C++**](https://github.com/UBKc/gorsel-odometri-cpp) | Estimates a camera's path from RGB-D video. ORB matching and PnP RANSAC come from OpenCV; I wrote the Gauss-Newton pose refinement and the sliding-window bundle adjustment (Schur complement) myself with Eigen. On TUM RGB-D, keyframes plus bundle adjustment cut trajectory error (ATE) from 0.073 to 0.028 m on fr1/desk and from 0.449 to 0.057 m on fr3/office, compared with plain frame-to-frame tracking. No loop closure, and it fails when people walk through the scene. | C++17 · Eigen · OpenCV · CMake |

### 🗣️ Natural Language Processing

| Project | Description | Stack |
|---|---|---|
| [**Turkish Sentiment Analysis**](https://github.com/UBKc/turkce-duygu-analizi) | TF-IDF + logistic regression versus BERTurk fine-tuned on my own GPU, on 300k+ Turkish reviews and tweets. With the same 120k examples, macro F1 goes from 0.895 to 0.924; biggest gains on store reviews and imbalanced product reviews. Error analysis by source, negation and label noise. | PyTorch · Transformers · scikit-learn |
| [**Turkish Named Entity Recognition**](https://github.com/UBKc/turkce-varlik-ismi-tanima) | Person / location / organization tagging on Turkish WikiANN: a hand-crafted feature CRF versus BERTurk fine-tuned on my own GPU. Entity F1 goes from 0.861 to 0.922; on names never seen in training from 0.753 to 0.866. | PyTorch · Transformers · sklearn-crfsuite |
| [**Turkish Semantic Search (RAG Retrieval)**](https://github.com/UBKc/turkce-anlamsal-arama) | Finding the passage that answers a Turkish question (XQuAD-tr): BM25 vs multilingual-e5 embeddings, hybrid RRF and a cross-encoder reranker, plus e5 fine-tuned on my own GPU. Sentence-level Recall@1 goes from 0.598 (BM25) to 0.741 (e5-base) and 0.841 with reranking; the hybrid and fine-tuning did not help, and I report why. | PyTorch · Sentence Transformers · rank-bm25 |
| [**Turkish RAG Question Answering with Small LLMs**](https://github.com/UBKc/turkce-llm-soru-cevap) | The answer-generation step of RAG: Qwen3 0.6B and 1.7B fine-tuned with LoRA / QLoRA on my 4 GB laptop GPU, compared with an extractive BERTurk baseline trained on the same data. With the correct paragraph, F1 rises from 0.28 (zero-shot) to 0.64 (1.7B QLoRA). I also measure hallucination when the paragraph does not contain the answer, and show that fine-tuning made the model answer more often with no context at all. | PyTorch · PEFT · bitsandbytes · Transformers |

### 🎙️ Speech & Time Series

| Project | Description | Stack |
|---|---|---|
| [**Keyword Spotting**](https://github.com/UBKc/sesli-komut-tanima) | Recognizes 35 spoken words (Speech Commands v0.02) with a 245k-parameter CNN on log-mel features I compute myself. 96.3% test accuracy; the 0.96 MB ONNX model runs in about 0.34 ms per clip on a laptop CPU. | PyTorch · ONNX Runtime |
| [**Electricity Consumption Forecasting**](https://github.com/UBKc/elektrik-tuketim-tahmini) | Day-ahead hourly forecasting for a single household: seasonal baselines vs LightGBM vs LSTM. The best baseline is hard to beat; LSTM lowers MAE from 0.430 to 0.399 kW, LightGBM has the lowest RMSE. | LightGBM · PyTorch · pandas |

### ⚡ Deployment & Optimization

| Project | Description | Stack |
|---|---|---|
| [**GPU Acceleration & Demo**](https://github.com/UBKc/gpu-hizlandirma-ve-demo) | Benchmarked my detection and segmentation models on an RTX 3050 Ti: TensorRT FP16 is about 7x faster than PyTorch with no meaningful accuracy loss. Three models served in one Gradio app. | TensorRT · ONNX Runtime · Gradio |
| [**Crack Detection in C++**](https://github.com/UBKc/catlak-tespiti-cpp) | Command-line program that runs my crack segmentation model without Python. On the 112 test images its masks are pixel-identical to the Ultralytics Python output. Model time is the same in both languages; end to end, C++ is about 8% faster. Built and tested on Windows and Ubuntu with GitHub Actions. | C++17 · ONNX Runtime · OpenCV · CMake |

### ♻️ Smart Recycling Bin

| Project | Description | Stack |
|---|---|---|
| [**Smart Recycling Bin**](https://github.com/UBKc/akilli-atik-ayristirma) | Raspberry Pi system that classifies waste from a camera image and sorts it into 5 bins with two servo motors. Team project, I am the team captain. | Python · Raspberry Pi · Gemini API |
| [**Waste Classification Model**](https://github.com/UBKc/atik-siniflandirma-modeli) | Offline model for the bin: YOLOv8n-cls fine-tuned on TrashNet, 89.97% test accuracy (91.56% on the bin's 5 compartments). A statically quantized INT8 ONNX version is 1.6 MB and 1.5x faster, at 86.81% on the Xeon CPU it was measured on; on my Ryzen laptop the same file gives 82.06% with default ONNX Runtime settings. | YOLOv8 · ONNX Runtime · scikit-learn |
| [**Zero-Shot Waste Classification with CLIP**](https://github.com/UBKc/clip-atik-siniflandirma) | How far can you get without training? CLIP zero-shot reaches 71.77%, a linear probe on CLIP features 89.45%, close to the fine-tuned YOLO. Turkish prompts collapse to 24%. | PyTorch · CLIP · scikit-learn |

### 📈 Optimization & Reinforcement Learning

| Project | Description | Stack |
|---|---|---|
| [**Genetic Algorithm for TSP**](https://github.com/UBKc/genetik-algoritma-tsp) | GA benchmarked on 4 TSPLIB instances against nearest neighbour and 2-opt; a memetic GA (GA + 2-opt) finds the known optimum of berlin52 and kroA100 in 10/10 runs. | Python · NumPy |
| [**Taxi-v3 Q-Learning**](https://github.com/UBKc/taxi-v3-q-learning) | A tabular Q-Learning agent for Gymnasium Taxi-v3; solves 100% of 1000 test episodes and all 300 possible start states, in 13 steps on average. | Python · Gymnasium |

### 💻 Software Engineering

| Project | Description | Stack |
|---|---|---|
| [**TaskFlow**](https://github.com/UBKc/taskflow) | Full-stack Kanban app with JWT auth, role-based access and drag & drop; security-tested with OWASP ZAP. | React · Node.js · PostgreSQL |
| [**Randevu**](https://github.com/UBKc/randevu) | Appointment booking system: available-slot calculation, double-booking prevented by a PostgreSQL exclusion constraint, tested under concurrent requests. | TypeScript · Prisma · PostgreSQL |

---

### 🛠️ Tech Stack

| | |
|---|---|
| **AI / ML** | Python · TensorFlow · Keras · PyTorch · scikit-learn · YOLO · OpenCV · CLIP · Hugging Face Transformers · Sentence Transformers · PEFT (LoRA / QLoRA) · LightGBM |
| **Deployment** | ONNX Runtime · TensorRT · INT8 / 4-bit quantization · FastAPI · Streamlit · Docker · Gradio · Flask · Raspberry Pi |
| **Languages** | Python · C++ · Java · C# · C · SQL · MATLAB · JavaScript / TypeScript |
| **Tools** | Git · Google Colab · VS Code · PyCharm · Android Studio · Microsoft SQL Server |

---

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/umut-boran-kayg%C3%BCn-85a009164/)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0005-9641-1967)
