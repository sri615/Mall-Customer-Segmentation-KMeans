# Mall Customer Segmentation using K-Means Clustering

## Project Overview

This project applies K-Means Clustering on the Mall Customers dataset to segment customers based on their Annual Income and Spending Score.

The Elbow Method is used to determine the optimal number of clusters, and the results are visualized with cluster centroids.

---

## Dataset

Dataset: Mall Customers Dataset

Columns:

- CustomerID
- Genre
- Age
- Annual Income (k$)
- Spending Score (1-100)

Features used for clustering:

- Annual Income (k$)
- Spending Score (1-100)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Google Colab

---

## Steps Performed

### 1. Load Dataset

```python
df = pd.read_csv(url)
```

### 2. Select Features

```python
X = df[['Annual Income (k$)', 'Spending Score (1-100)']]
```

### 3. Find Optimal K using Elbow Method

```python
wcss = []

for i in range(1,11):
    kmeans = KMeans(n_clusters=i, random_state=42)
    kmeans.fit(X)
    wcss.append(kmeans.inertia_)
```

### 4. Train K-Means Model

```python
kmeans = KMeans(n_clusters=5, random_state=42)
y_kmeans = kmeans.fit_predict(X)
```

### 5. Visualize Clusters and Centroids

Customer groups are visualized using a scatter plot and cluster centroids.

---

## Results

- Optimal Number of Clusters (K): 5
- Customer Segments Identified: 5
- Cluster Labels Generated
- Centroids Calculated
- Cluster Visualization Created

---

## Output

### Elbow Method Plot

Used to determine the optimal value of K.

### Customer Segmentation Plot

Shows:

- Different customer clusters
- Cluster centroids
- Spending behavior patterns


## Conclusion

K-Means Clustering successfully segmented mall customers into 5 distinct groups based on income and spending behavior. This segmentation can help businesses target customers more effectively and improve marketing strategies.