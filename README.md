<div align="center">

  <h1>🥗🩺 Nutrition & Dietetics Analytics</h1>
  <p><strong>Translating Clinical Nutrition, Medical Nutrition Therapy (MNT) & Regional Public Health Data into Actionable Evidence</strong></p>
  <p><em>A cozy, multi-notebook computational nutrition and dietetics portfolio exploring Southeast Asian malnutrition patterns, Medical Nutrition Therapy research, and applied nutritional sciences in Python.</em></p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.10+-2E6F5E?style=for-the-badge&logo=python&logoColor=FAF9F6" alt="Python" />
    <img src="https://img.shields.io/badge/Jupyter-5_Notebooks-D97742?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebooks" />
    <img src="https://img.shields.io/badge/Domain-Clinical_Nutrition_&_MNT-182622?style=for-the-badge&logo=heart&logoColor=FAF9F6" alt="Clinical Nutrition & MNT" />
    <img src="https://img.shields.io/badge/Focus-Public_Health_&_SEA-2E6F5E?style=for-the-badge&logo=globe&logoColor=white" alt="Public Health & SEA" />
  </p>

  <p>
    <a href="#-notebook-launchpad">Launch Notebooks</a> •
    <a href="#-analytical-workflow">Analytical Workflow</a> •
    <a href="#-interactive-notebook-explorer">Deep-Dive Explorer</a> •
    <a href="#-repository-anatomy">Structure</a> •
    <a href="#-quickstart">Run Locally</a>
  </p>

</div>

---

## 🌱 Why Nutritional & Dietetics Data Science?

Effective nutrition interventions sit at the intersection of **clinical biochemistry**, **dietetic practice**, and **population-level epidemiology**. This repository brings together five exploratory and analytical Jupyter notebooks spanning **Southeast Asian malnutrition surveillance**, **Medical Nutrition Therapy (MNT)**, and **applied nutritional science modeling**—turning raw dietary and health indicators into clear, reproducible insights.

---

## 🚀 Notebook Launchpad

Click any badge below to inspect rendered plots in **NBViewer** or run the code interactively in **Google Colab**:

| Notebook | Focus Area | Analytical Scope | Interactive Launch |
| :--- | :--- | :--- | :--- |
| **`MalnutritionSEAipynb.ipynb`** | 🌏 **Southeast Asia Malnutrition** | Regional nutritional burden analysis, undernutrition/overnutrition indicators, and public health trend visualization. | [![Open In Colab](https://img.shields.io/badge/Colab-Run-D97742?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/MalnutritionSEAipynb.ipynb) [![NBViewer](https://img.shields.io/badge/NBViewer-Read-2E6F5E?style=flat-square&logo=jupyter&logoColor=white)](https://nbviewer.org/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/MalnutritionSEAipynb.ipynb) |
| **`MNTResearch.ipynb`** | 🩺 **Medical Nutrition Therapy (MNT)** | Clinical dietetics inquiry, therapeutic dietary protocols, and condition-specific nutritional assessment. | [![Open In Colab](https://img.shields.io/badge/Colab-Run-D97742?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/MNTResearch.ipynb) [![NBViewer](https://img.shields.io/badge/NBViewer-Read-2E6F5E?style=flat-square&logo=jupyter&logoColor=white)](https://nbviewer.org/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/MNTResearch.ipynb) |
| **`Nutritional Sciences Project.ipynb`** | 🧬 **Nutritional Sciences Capstone** | Comprehensive dietary intake profiling, nutrient-adequacy evaluation, and statistical visualization. | [![Open In Colab](https://img.shields.io/badge/Colab-Run-D97742?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/Nutritional%20Sciences%20Project.ipynb) [![NBViewer](https://img.shields.io/badge/NBViewer-Read-2E6F5E?style=flat-square&logo=jupyter&logoColor=white)](https://nbviewer.org/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/Nutritional%20Sciences%20Project.ipynb) |
| **`Fiscera.ipynb`** | 📊 **Fiscera Dietary & Health Study** | Structured exploratory data analysis, cohort segmentation, and visual storytelling on nutrition outcomes. | [![Open In Colab](https://img.shields.io/badge/Colab-Run-D97742?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/Fiscera.ipynb) [![NBViewer](https://img.shields.io/badge/NBViewer-Read-2E6F5E?style=flat-square&logo=jupyter&logoColor=white)](https://nbviewer.org/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/Fiscera.ipynb) |
| **`project1_ipynb.ipynb`** | 🧪 **Foundational Nutrition Modeling** | Core data cleaning, anthropometric/dietary variable exploration, and baseline statistical modeling. | [![Open In Colab](https://img.shields.io/badge/Colab-Run-D97742?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/project1_ipynb.ipynb) [![NBViewer](https://img.shields.io/badge/NBViewer-Read-2E6F5E?style=flat-square&logo=jupyter&logoColor=white)](https://nbviewer.org/github/lutviabdullah/Nutrition-Dietetics-Analytics/blob/main/project1_ipynb.ipynb) |

---

## 🧭 Analytical Workflow

```mermaid
flowchart LR
    subgraph Inputs["🥗 Nutrition & Clinical Inputs"]
        I1["🌏 Regional Epidemiological Datasets"]
        I2["🩺 Clinical & Dietary Intake Records"]
    end

    subgraph Process["🔬 Python Analytical Engine"]
        P1["🧹 Data Cleaning & Nutrient Normalization"]
        P2["📈 Statistical & Exploratory Analysis"]
        P3["🎨 Visual Storytelling & Cohort Profiling"]
    end

    subgraph Outcomes["🎯 Dietetics & Public Health Impact"]
        O1["📋 Evidence-Based MNT Insights"]
        O2["🏛️ Targeted Nutrition Policy & Programs"]
    end

    I1 & I2 --> P1 --> P2 --> P3 --> O1 & O2

    style Inputs fill:#FAF9F6,stroke:#182622,color:#182622
    style Process fill:#2E6F5E,stroke:#182622,color:#FAF9F6
    style Outcomes fill:#D97742,stroke:#182622,color:#FAF9F6
