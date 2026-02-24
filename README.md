# clustering-task8
In this task, I implemented K-Means clustering to perform unsupervised learning on a customer dataset. The goal was to group customers based on similar characteristics.
#Dataset
I used the Mall Customers dataset from Kaggle.
From the dataset, I selected:
* Annual Income (k$)
* Spending Score (1-100)
These two features help in identifying different customer segments.
First, I loaded the dataset using pandas and checked the basic structure of the data.
Then, I selected the important features required for clustering.
Since K-Means works better when data is scaled, I used StandardScaler to normalize the values.
After scaling the data:
* I applied the Elbow Method to find the optimal number of clusters.
* Based on the graph, I selected K = 5.
* Then I fitted the K-Means model and assigned cluster labels to each customer.
To evaluate the clustering performance, I calculated the Silhouette Score.
Finally, I visualized the clusters using matplotlib. I also used PCA to reduce the data to 2D for better visualization.
#Libraries Used
* pandas
* matplotlib
* scikit-learn
#Results
The model successfully divided customers into 5 different groups based on their income and spending behavior.
The Silhouette Score indicated that the clustering was reasonably good.
#What I Learned
Through this task, I understood:
* How unsupervised learning works
* How K-Means clustering forms clusters
* Importance of feature scaling
* How to determine optimal clusters using Elbow Method
* How to evaluate clustering using Silhouette Score
This task helped me gain practical experience in clustering and data visualization.


If you want, I can also give:

* 🔥 Slightly more impressive version (for internship reviewers)
* 📊 Version with screenshot section
* 🎯 Very short version (if they prefer minimal README)
