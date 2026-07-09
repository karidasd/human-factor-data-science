![Human Factor Banner](human_factor_banner.png)

# 🧪 Human Factor in Data Science

![Human Factor in AI](https://img.shields.io/badge/Focus-AI_Ethics-blueviolet?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

Welcome to the **Human Factor in Data Science** repository. 

Data is objective, but humans are not. This repository explores the intersection of Cognitive Biases, Algorithmic Fairness, and Human-AI Interaction. It contains interactive Jupyter Notebooks that simulate how human prejudice leaks into Machine Learning models, alongside a curated Awesome List of resources.

---

## 📂 Repository Structure

* **`awesome-human-factor-data-science.md`**: A curated list of resources including Microsoft HAX, Google PAIR, cognitive biases in ML, and real-world case studies like IBM Watson Oncology.
* **`notebooks/`**:
  * `01_Cognitive_Bias_in_Data_Collection.ipynb`: An Exploratory Data Analysis (EDA) notebook proving how Confirmation Bias hides Ageism and Sexism in a dataset.
  * `02_Algorithmic_Fairness_and_Disparate_Impact.ipynb`: Training an ML model on biased data and using Disparate Impact metrics to reveal its ethical failures.
  * `03_The_Bias_Correction_Fairlearn.ipynb`: Using Microsoft's `Fairlearn` on the Adult Census Dataset to algorithmically mitigate demographic parity differences.
  * `04_Data_Labeler_Disagreement.ipynb`: Computing Cohen's and Fleiss' Kappa on annotator logs to show how human disagreement ruins Ground Truth.
  * `05_Overfitting_To_Human_Intuition.ipynb`: A P-Hacking (Data Snooping) simulation demonstrating how a Data Scientist forces a model to confirm the CEO's false gut-feeling.
* **`data/`**:
  * `hr_hiring_simulated.csv`: A synthetic dataset built to contain hidden cognitive biases.
  * `labeler_annotations.csv`: Synthetic logs of 3 human annotators (A, B, C) grading text toxicity.
  * `sales_p_hacking.csv`: A seasonal sales dataset with zero relation to ad spend, built to trap data scientists into P-Hacking.

## 🚀 Quick Start

To run the interactive notebooks locally, clone the repository and install the dependencies:

```bash
git clone https://github.com/karidasd/human-factor-data-science.git
cd human-factor-data-science
pip install -r requirements.txt
jupyter notebook
```

---
*Developed by DARKAIS - Building Responsible, Human-Centric AI.*
