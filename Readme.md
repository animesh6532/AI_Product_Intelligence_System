# 🛍️ AI Product Intelligence System

<p align="center">
  <img src="banner.png" alt="AI Product Intelligence System Banner" width="100%">
</p>

<p align="center">
  <strong>AI-Powered Product Recommendation, Duplicate Detection, Unique Catalog Creation & Reverse Product Search for E-Commerce Platforms</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/Deep%20Learning-ResNet50-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Vector%20Search-FAISS-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Clustering-DBSCAN-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-yellow?style=for-the-badge&logo=jupyter">
</p>

---

## 📌 Project Overview

Modern e-commerce platforms contain millions of products uploaded by different sellers. This often results in duplicate listings, poor catalog quality, and difficulty in discovering relevant products.

The **AI Product Intelligence System** leverages Computer Vision, Vector Search, and Clustering techniques to automatically:

* Recommend complementary products
* Detect duplicate and near-duplicate products
* Generate a clean and optimized product catalog
* Enable reverse product search using text queries

This project demonstrates practical applications of Artificial Intelligence for large-scale product intelligence systems.

---

## 🎯 Objectives

### Task 1 — Smart Product Recommendation Engine

Recommend complementary products based on product categories.

**Example**

Input:

```text
Running Shoes
```

Output:

```text
Sports Socks
Fitness Watch
Water Bottle
```

---

### Task 2 — Duplicate Product Detection & Unique Catalog Creation

Automatically identify visually similar products and create a clean catalog containing only unique products.

**Workflow**

```text
Product Images
      ↓
ResNet50 Embeddings
      ↓
DBSCAN Clustering
      ↓
Duplicate Groups
      ↓
Unique Product Catalog
```

---

### Task 3 — Reverse Product Search

Search products using natural language text queries.

**Example**

Input:

```text
blue shirt
```

Output:

```text
Men Blue Casual Shirt
Blue Checked Shirt
Slim Fit Blue Shirt
```

---

## 🏗️ System Architecture

```text
Fashion Product Images
            │
            ▼
      ResNet50 Encoder
            │
            ▼
      Image Embeddings
            │
            ▼
        FAISS Index
            │
 ┌──────────┼──────────┐
 │          │          │
 ▼          ▼          ▼

Reverse   Duplicate   Recommendation
Search    Detection      Engine

            │
            ▼

      Unique Catalog
```

---

## 🧠 Technology Stack

| Component               | Technology       |
| ----------------------- | ---------------- |
| Programming Language    | Python           |
| Deep Learning Model     | ResNet50         |
| Feature Extraction      | Image Embeddings |
| Similarity Search       | FAISS            |
| Clustering              | DBSCAN           |
| Data Processing         | Pandas, NumPy    |
| Machine Learning        | Scikit-Learn     |
| Visualization           | Matplotlib       |
| Development Environment | Jupyter Notebook |

---

## 📂 Dataset

**Fashion Product Images Dataset**

Dataset contains:

* Product Images
* Product Metadata
* Category Information
* Product Attributes

Metadata Fields:

```text
id
gender
masterCategory
subCategory
articleType
baseColour
season
usage
productDisplayName
```

---

## 🔍 Key Features

### Smart Product Recommendation

* Category-based recommendations
* Cross-selling simulation
* Personalized product suggestions

### Duplicate Product Detection

* Embedding-based similarity analysis
* Automatic duplicate grouping
* Near-duplicate identification

### Unique Catalog Creation

* Reduces catalog redundancy
* Improves search efficiency
* Enhances catalog quality

### Reverse Product Search

* Text-based product retrieval
* Fast search experience
* Metadata-driven matching

### Embedding Visualization

* PCA-based dimensionality reduction
* Product cluster analysis
* Embedding space exploration

---

## 📈 Results

### Product Recommendation

Successfully recommends complementary products based on category relationships.

### Duplicate Detection

* Identified visually similar product groups
* Reduced catalog redundancy
* Generated unique product clusters

### Reverse Search

* Retrieves relevant products from natural language queries
* Supports efficient product discovery

### Embedding Analysis

* PCA visualization confirms meaningful feature clustering
* Similar products naturally form dense groups

---

## 🚀 Project Workflow

```text
Load Dataset
      ↓
Image Preprocessing
      ↓
ResNet50 Feature Extraction
      ↓
Generate Embeddings
      ↓
FAISS Indexing
      ↓
DBSCAN Clustering
      ↓
Duplicate Detection
      ↓
Unique Catalog Generation
      ↓
Recommendation Engine
      ↓
Reverse Product Search
```

---

## 📊 Evaluation Metrics

| Metric                   | Purpose                              |
| ------------------------ | ------------------------------------ |
| Search Accuracy          | Quality of retrieved products        |
| Duplicate Detection Rate | Identification of duplicate products |
| Catalog Reduction        | Number of duplicates removed         |
| Recommendation Relevance | Quality of recommendations           |

---

## 💼 Real-World Applications

* E-Commerce Product Intelligence
* Marketplace Catalog Management
* Product Discovery Systems
* Duplicate Product Removal
* Recommendation Systems
* Search Optimization Platforms

---

## 🔮 Future Enhancements

* CLIP-based Multimodal Search
* Semantic Product Retrieval
* Real-Time Recommendation Engine
* Streamlit Dashboard Deployment
* Product Description Generation
* User Behavior-Based Recommendations

---

## 👨‍💻 Author

**Animesh Sahoo**

B.Tech CSE (AI & ML)
Brainware University

🔗 LinkedIn: https://linkedin.com/in/animesh-sahoo-b03151302

🔗 GitHub: https://github.com/animesh6532

---

## ⭐ Acknowledgements

This project was developed as part of the **GEN AI Bootcamp Day 2 Challenge**, focusing on AI-powered product intelligence systems for modern e-commerce platforms.
