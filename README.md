# 🎮 **Video Game Content-Based Recommender System**

## **Table of Contents**
1. [Introduction](#introduction)
2. [Dataset Description](#dataset-description)
3. [Project Workflow](#project-workflow)
4. [Data Preparation](#data-preparation)
5. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
6. [Content-Based Recommendation System](#content-based-recommendation-system)
7. [Model Evaluation](#model-evaluation)
8. [Visualizations and Results](#visualizations-and-results)
9. [Requirements](#requirements)
10. [Usage](#usage)
11. [Conclusion](#conclusion)

---

## **1. Introduction**

This project implements a **Content-Based Filtering Recommender System** to suggest video games based on their attributes such as **genre**, **platform**, **scores**, and other features. Content-based filtering computes similarities between items based on their features to provide reliable and accurate recommendations.

---

## **2. Dataset Description**

The dataset used contains detailed information about video games:

- **Basic Information**:
    - `Name`: Name of the game
    - `Year_of_Release`: Year the game was released
    - `Platform`: Gaming platform (e.g., PS2, Xbox, PC)
    - `Genre`: Game genre (e.g., Sports, Action, Role-Playing)
    - `Publisher`: Game publisher

- **Numerical Features**:
    - `Critic_Score`: Average critic score
    - `User_Score`: Average user score
    - `Sales`: Regional and global sales data

- **Encoded Features**:
    - One-hot encoded columns for `Genre`, `Platform`, and `Publisher`.

---

## **3. Project Workflow**

1. **Data Preparation**: Loading and cleaning the dataset, handling missing values, and encoding categorical features.
2. **Data Preprocessing**: Removing outliers, imputing missing scores, and calculating a combined score for recommendations.
3. **EDA**: Analyzing distributions and trends of game features, scores, platforms, and publishers.
4. **Content-Based Filtering**: Building a recommender system using cosine similarity.
5. **Model Evaluation**: Generating recommendations and comparing similarity scores.
6. **Visualizations**: Visualizing recommendations, pairwise similarities, and score distributions.

---

## **4. Data Preparation**

### Key Steps:
- **Loading Data**: Read the CSV file using Pandas.
- **Handling Missing Values**: Use `KNNImputer` to fill missing numeric values for scores and sales.
- **Outlier Removal**: Remove extreme values using the **IQR method**.
- **One-Hot Encoding**: Convert categorical features (`Genre`, `Platform`, `Publisher`) into binary (0/1) format.

---

## **5. Exploratory Data Analysis (EDA)**

### **Key Visualizations:**
1. **Genre Distribution**:
    - A bar plot showing the most common video game genres.
2. **Combined Score Distribution**:
    - A histogram showing the distribution of combined scores across all games.
3. **Top Publishers**:
    - A bar plot highlighting the top 10 publishers based on the number of games.
4. **Platform Distribution**:
    - A pie chart displaying the percentage share of games on each platform.
5. **Heatmap (Pairwise Similarity)**:
    - A heatmap showing the pairwise cosine similarity between a subset of games.


---

## **6. Content-Based Recommendation System**

The recommender system uses **cosine similarity** to compute the similarity between video games based on their features.

### **Key Steps**:
1. Compute similarity scores using the `cosine_similarity` metric.
2. Use `NearestNeighbors` to find the most similar games for a given input game.
3. Rank games based on their **Combined Scores**.


---

## **7. Model Evaluation**

The recommender system is evaluated by:
- **Relevance**: Checking whether recommended games belong to similar genres or platforms.
- **Similarity Scores**: Visualizing cosine similarity between the target game and its recommendations.

---

## **8. Visualizations and Results**

### **Visualize Recommendations**
Plot the similarity scores of the top recommended games.


### **Additional Visualizations**:
1. **Heatmap**:
    - Visualize pairwise cosine similarity for a subset of games.
2. **Score Comparisons**:
    - Compare the combined scores of the top recommended games.

---

## **9. Requirements**

The following libraries are required to run this project:

- **pandas**
- **numpy**
- **scikit-learn**
- **matplotlib**
- **seaborn**

Install them using the following command:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

## **10. Usage**

### **Steps to Run the Project**:
1. Clone or download the project repository.
2. Place the dataset file (`Video_Games.csv`) in the working directory.
3. Install the required libraries using the above command.
4. Run the notebook or script to:
    - Clean the data
    - Perform EDA
    - Generate game recommendations


---

## **11. Conclusion**

In this project, we built a **Content-Based Filtering Recommender System** for video games using their features such as genre, platform, and scores. The system provides reliable and relevant recommendations based on item similarities computed using cosine similarity.

### **Key Highlights**:
- Cleaned and preprocessed the dataset effectively.
- Conducted detailed **Exploratory Data Analysis** with insightful visualizations.
- Implemented a content-based filtering algorithm using `NearestNeighbors`.
- Visualized recommendations, pairwise similarities, and score comparisons.

