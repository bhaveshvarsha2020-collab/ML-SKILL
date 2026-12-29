# Mall Customer Segmentation using K-Means Clustering

## Project Overview

This project analyzes mall customer data and groups customers into segments based on their **Annual Income** and **Spending Score**. It uses the **K-Means clustering** algorithm to identify customer groups with similar spending patterns.

The analysis is performed in a Jupyter Notebook using Python, Pandas, Matplotlib, Seaborn, and Scikit-learn.

## Dataset

**File:** `Mall_Customers.csv`

The dataset contains 200 customer records and the following five columns:

| Column | Description |
|---|---|
| `CustomerID` | Unique ID assigned to each customer |
| `Gender` | Customer's gender |
| `Age` | Customer's age |
| `Annual Income (k$)` | Customer's annual income in thousands |
| `Spending Score (1-100)` | Spending score assigned by the mall, from 1 to 100 |

For clustering, the notebook uses `Annual Income (k$)` and `Spending Score (1-100)`.

## Project Objectives

- Explore and understand the mall customer dataset.
- Check for missing values and duplicate records.
- Examine the distributions of annual income and spending score.
- Scale the selected features before clustering.
- Use the Elbow Method to examine a suitable number of clusters.
- Apply K-Means clustering with **5 clusters**.
- Visualize the customer segments and cluster centroids.
- Evaluate the clustering with the Silhouette Score.
- Summarize the number of customers and average income and spending score in each cluster.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. **Import libraries** – Load the Python libraries required for data analysis and clustering.
2. **Load the dataset** – Read `Mall_Customers.csv` into a Pandas DataFrame.
3. **Explore the data** – Display the first rows, dataset dimensions, information, descriptive statistics, missing values, and duplicate count.
4. **Prepare the features** – Rename the income and spending-score columns and select them for clustering.
5. **Visualize distributions** – Create histograms and box plots for annual income and spending score.
6. **Scale the features** – Apply `StandardScaler` so the selected features are on a comparable scale.
7. **Choose the cluster count** – Calculate inertia for values of *k* from 1 to 10 and plot the Elbow Method graph.
8. **Perform clustering** – Fit K-Means using `n_clusters=5`, `k-means++` initialization, `random_state=42`, and `n_init=10`.
9. **Visualize clusters** – Plot customers by annual income and spending score, with cluster centroids.
10. **Evaluate and summarize** – Calculate the Silhouette Score and display each cluster's customer count, average income, and average spending score.

## How to Run the Project

1. Download or clone this project repository.
2. Keep `Mall_Customers.csv` and `Untitled.ipynb` in the same folder.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Untitled.ipynb`.
6. Run the notebook cells in order.

## Expected Outputs

When the notebook is run, it produces:

- Dataset preview and basic dataset information.
- Missing-value and duplicate-record checks.
- Descriptive statistics.
- Histograms and box plots for annual income and spending score.
- An Elbow Method graph.
- A customer-segmentation scatter plot showing five clusters and their centroids.
- The Silhouette Score for the clustering.
- A cluster summary containing customer count, average annual income, and average spending score.

*The actual cluster values and Silhouette Score are calculated when the notebook is executed.*

## Repository Structure

```text
Mall-Customer-Segmentation/
├── Mall_Customers.csv
├── Untitled.ipynb
└── README.md
```

## Conclusion

This project demonstrates how K-Means clustering can be used to segment mall customers using annual income and spending score. The resulting groups can help a business understand different customer spending patterns and support data-driven marketing and customer-engagement decisions.
