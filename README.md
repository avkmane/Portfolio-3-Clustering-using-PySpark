# Clustering Portfolio Project using PySpark

This portfolio project demonstrates clustering analysis using PySpark on three real-world datasets:

- Uber Pickup Location Data
- Wholesale Customer Grocery Data
- Credit Card Customer Behavior Data

The analysis includes KMeans clustering, Elbow Method, Silhouette Score evaluation, and Principal Component Analysis (PCA) for dimensionality reduction and visualization.

---

## Datasets Used

1. **Uber Dataset**
   - Latitude and Longitude data to identify pickup clusters in geographic regions.

2. **Grocery Dataset**
   - Wholesale customer data covering product categories such as Fresh, Milk, Grocery, Frozen, etc.

3. **Customer Dataset**
   - Financial and behavioral attributes of credit card users, including balance, purchases, payments, and transaction frequencies.

---

## Technologies

- PySpark (MLlib)
- Google Colab / Jupyter Notebook
- Matplotlib
- Pandas
- PCA (Principal Component Analysis)

---

## Project Workflow

Each dataset follows the steps below:

1. **Data Loading and Cleaning**
   - Null values handled appropriately.
   
2. **Feature Engineering**
   - Feature selection using `VectorAssembler`
   - Feature scaling using `StandardScaler` where applicable

3. **Clustering using KMeans**
   - Multiple values of `k` (from 3 to 20) tested
   - Evaluation using:
     - Within Set Sum of Squared Errors (WSS) for Elbow Method
     - Silhouette Score for cluster quality

4. **Dimensionality Reduction**
   - PCA applied for visualization on higher-dimensional datasets (Grocery and Customer)

5. **Cluster Visualization**
   - 2D scatter plots created for visual inspection of cluster separation

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/clustering-portfolio.git
   cd clustering-portfolio
