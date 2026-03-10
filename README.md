# Credit Card Data Insight

## 1 Executive Summary & Problem Statement

Modern banking faces a dual imperative: **risk mitigation** against sophisticated financial crime and **revenue optimization** through personalized customer engagement. Traditional analytical models, which treat these challenges in isolation, often fail due to the inherent noise and severe class imbalance (fraud $\approx$ 0.58%) in transaction data.

This project addresses this duality by developing a unified, multi-module framework built upon robust machine learning techniques. The core strategy is to first understand the **latent behavioral archetypes** of our customers, and then leverage this behavioral context to enhance both risk management and strategic marketing.

***

### 1.1 Project Objectives and Strategic Integration

The project is structured into three interconnected modules designed to provide comprehensive, actionable insights across the organization:

| Module | Primary Goal | Business Value & Outcome |
| :--- | :--- | :--- |
| **I. Behavioral Segmentation (Unsupervised)** | To uncover intrinsic structures and group customers based on dynamic lifestyle and spending habits. | Derivation of 3-4 distinct **Customer Personas** (e.g., VIP, Mainstream, At-Risk) to serve as a blueprint for precision marketing and churn mitigation. |
| **II. Fraud Detection (Supervised)** | To develop a high-performance, real-time warning system to identify and classify fraudulent transactions. | Application of **Ensemble Learning (CatBoost & Soft Voting)** and optimized thresholding to achieve high **Precision** ($\ge 0.90$), minimizing financial loss and preserving customer trust. |
| **III. Next Purchase Prediction (Supervised)** | To forecast the *category* of a customer's subsequent transaction based on their purchase history. | Enabling highly targeted, timely marketing interventions (e.g., promotional push notifications) to increase **transaction velocity** and **discretionary spend**. |

#### Strategic Flow: Context is Prediction

The modules are sequentially integrated to maximize value. The **Unsupervised Learning** framework generates the powerful `Cluster_Label` feature, which is then fed into both **Supervised Learning** models (Fraud and Next Purchase Prediction). This critical link provides the supervised models with essential **behavioral context**, significantly improving their predictive accuracy and robustness.

***

### 1.2 Advanced Methodology

To ensure scientifically robust and operationally deployable results, the analysis adopts advanced techniques across all phases:

* **Advanced Feature Engineering:** The study transcends static metrics by engineering dynamic features like **Geospatial Radius of Gyration** (mobility), **Spending Entropy** (habit predictability), and **Temporal Ratios** (night/weekend preference).
* **Model Validation:** The segmentation relies on **Dual-Metric Validation** (**Elbow Method** and **Silhouette Score**) for optimal cluster selection, with **HDBSCAN** retained for structural confirmation and outlier detection.
* **Operationalization:** Complex predictive and clustering models are converted into a simple **Rule-Based System** (via Decision Trees) to allow marketing and risk teams to apply real-time segmentation logic without relying on machine learning infrastructure.
* **Temporal Analysis:** The project includes a **Cluster Transition Matrix** to assess the dynamic stability of the segments across time (Q1 vs. Q4), providing crucial data for long-term churn risk assessment.
