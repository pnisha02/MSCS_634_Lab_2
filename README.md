# MSCS 634 Lab 3: Clustering Analysis

## Purpose

This lab applies K-Means and K-Medoids clustering to the Wine dataset from scikit-learn. The data is standardized using z-score normalization, grouped into three clusters, evaluated using the Silhouette Score and Adjusted Rand Index (ARI), and visualized using a two-dimensional PCA projection.

## Files

- `MSCS_634_Lab_3_Clustering.ipynb` – complete Jupyter Notebook
- `lab3_clustering.py` – Python script version of the analysis
- `requirements.txt` – required Python packages
- `outputs/clustering_comparison.png` – clustering visualization
- `outputs/clustering_metrics.csv` – performance results
- `screenshots` – screenshots of the notebook code and output


## How to Run

1. Open Command Prompt or Anaconda Prompt in this folder.
2. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `MSCS_634_Lab_3_Clustering.ipynb`.
5. Select **Kernel > Restart Kernel and Run All Cells**.

No external dataset download is needed because the Wine dataset is loaded directly from scikit-learn.

## Key Insights

Both algorithms identify meaningful structure in the standardized Wine data. K-Means produced a Silhouette Score of **0.2849** and an ARI of **0.8975**. K-Medoids produced a Silhouette Score of **0.2676** and an ARI of **0.7411**. Therefore, K-Means produced slightly better-defined clusters and much closer agreement with the known wine classes in this run.

K-Means is generally faster and works well when clusters are compact and roughly spherical. K-Medoids selects actual observations as cluster representatives and is often more resistant to outliers, although it requires more computation. Because the final visualization uses PCA, it is a two-dimensional projection of the original 13 standardized features.

## Challenges and Decisions

The main challenge was comparing clusters containing 13 features in a clear graph. PCA was used only for visualization, while clustering and evaluation were performed on all standardized features. A self-contained PAM-style K-Medoids function was used to avoid requiring the sometimes difficult-to-install `scikit-learn-extra` package.

## Author

Nisha  
Advanced Big Data and Data Mining (MSCS-634-B01)  
Lab 3: Clustering Analysis Using K-Means and K-Medoids Algorithms
