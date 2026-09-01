# ML_Analyze

A collection of Machine Learning projects covering **supervised** and **unsupervised** learning techniques, from object detection & segmentation to clustering and regression.

---

## 📂 Repository Structure

```
ML_Analyze/
├── Object-Perception-Project/   # Computer Vision — Detection & Segmentation
├── Unsupervised-Learning-Project/ # Unsupervised Learning — Clustering & Regression
└── README.md
```

---

## 🔥 Project 1 — Object Perception (Detection & Segmentation)

**Goal:** Detect and segment objects (firefighters, fire, smoke) in images using pre-trained deep learning models.


| Notebook | Description |
|----------|-------------|
| `Part1_Object_Detection.ipynb` | Object detection using YOLOv8 on a fire/firefighter dataset |
| `Part2_Segmentation.ipynb` | Semantic segmentation for pixel-level classification |

**Key assets:**
- `Fire_dataset/` — Training images and labels
- `Model/` — Saved model weights
- `Result/`, `detection_results/`, `firefighter_analysis/` — Output results and analysis
- `Machine_learning_project_report.md` — Detailed project report

**Tech stack:** Python · PyTorch · YOLOv8 (Ultralytics) · OpenCV · Matplotlib

---

## 🏠 Project 2 — Unsupervised Learning (Airbnb Price Analysis)

**Goal:** Explore, model, and cluster Airbnb listings to uncover pricing patterns and listing types.
Analysé plus de 10 000 annonces Airbnb et développé des modèles de Machine Learning non supervisé (clustering) pour segmenter les profils d’annonces et identifier les principaux facteurs associés aux niveaux de prix.

| Notebook | Description |
|----------|-------------|
| `01_Exploration_Donnees.ipynb` | Exploratory Data Analysis (EDA) |
| `02_Regression_Prix.ipynb` | Price regression models |
| `03_Classification_Type.ipynb` | Listing type classification |
| `04_Clustering_Unsupervised.ipynb` | K-Means / hierarchical clustering |

**Key assets:**
- `Airbnb_dataset/` — Raw dataset
- `data_cleaned.csv` / `data_with_clusters.csv` — Processed data
- `visualizations/` — Generated plots and charts
- `RAPPORT_PROJET.md` — Project report (FR)
- `ANALYSE_VISUALISATIONS.md` — Visualization analysis (FR)

**Tech stack:** Python · Scikit-learn · Pandas · Seaborn · Matplotlib

---

## 🚀 Getting Started

1. **Clone this repository**
   ```bash
   git clone https://github.com/jeoram/ML_Analyze.git
   cd ML_Analyze
   ```

2. **Install dependencies**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn torch ultralytics opencv-python
   ```

3. **Open the notebooks**
   ```bash
   jupyter notebook
   ```

---

## 📝 License

This project is for educational purposes.

---

> **Author:** [jeoram](https://github.com/jeoram)
