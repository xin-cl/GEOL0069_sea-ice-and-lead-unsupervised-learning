# Sea Ice and Lead Unsupervised Learning

<!-- GETTING STARTED -->
## Getting Started

This project is developed using Google Colab, a cloud-based environment for authoring, executing, and sharing Python notebooks. Colab offers complimentary access to high-performance GPU and TPU accelerators, removing the requirement for dedicated local hardware. It integrates directly with Google Drive, enabling straightforward storage, versioning, and distribution of notebooks.

The platform also supports real-time collaboration, allowing multiple contributors to edit and run code within the same document concurrently, which enhances workflow efficiency and team coordination. With built-in support for widely used Python libraries and machine learning frameworks, Colab is well-suited for data science, deep learning, and general software development tasks.

You can open and run the notebook by clicking the Google Colab link provided in the .ipynb file included in this repository.

### Prerequisites

The following packages and dependencies needs to be installed to run the code.
* Using pip install:
  ```sh
  !pip install netCDF4
  !pip install basemap
  !pip install cartopy
  ```
* Mounting Google Drive on Google Colab
  ```sh
  from google.colab import drive
  drive.mount('/content/drive')
  ```

<!-- CONTEXT -->
## Context

A primary objective of the Sentinel-3 mission is to quantify sea surface topography. These measurements support a broad range of oceanographic applications, including monitoring sea level variability, sea-ice extent, and near-surface wind speed, as well as analyzing ocean circulation patterns such as currents, waves, eddies, and tides.

For comprehensive technical and mission-specific details, refer to the [Copernicus Sentinel Online Website](https://sentinels.copernicus.eu/web/sentinel/missions/sentinel-3) or consult the [Sentinel-3 Altimetry User Guide](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-3-altimetry).

Altimetry satellites acquire surface information by transmitting radar pulses toward the Earth. When these signals interact with the surface, a portion of the energy is scattered back to the sensor; this returned signal is known as the echo. The round-trip travel time of the radar pulse is used to calculate surface elevation with high precision.

Variations in the physical and electromagnetic properties of surface materials influence both the amplitude and waveform of the returned echo. By analyzing these characteristics, it is possible to infer surface conditions. In this project, echo waveform analysis is specifically applied to discriminate between sea ice and leads.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- INTRODUCTION -->
# Introduction to unsupervised learning

## K-means Clustering
K-means clustering is a type of unsupervised learning algorithm used for partitioning a dataset into a set of k groups (or clusters), where k represents the number of groups pre-specified by the analyst. It classifies the data points based on the similarity of the features of the data {cite}macqueen1967some. The basic idea is to define k centroids, one for each cluster, and then assign each data point to the nearest centroid, while keeping the centroids as small as possible.

### Why K-means for Clustering?
K-means clustering is particularly well-suited for applications where:
- **The structure of the data is not known beforehand**: K-means doesn’t require any prior knowledge about the data distribution or structure, making it ideal for exploratory data analysis.
- **Simplicity and scalability**: The algorithm is straightforward to implement and can scale to large datasets relatively easily.

### Key Components of K-means
- **Choosing K**: The number of clusters (k) is a parameter that needs to be specified before applying the algorithm.
- **Centroids Initialization**: The initial placement of the centroids can affect the final results.
- **Assignment Step**: Each data point is assigned to its nearest centroid, based on the squared Euclidean distance.
- **Update Step**: The centroids are recomputed as the center of all the data points assigned to the respective cluster.

### The Iterative Process of K-means
The assignment and update steps are repeated iteratively until the centroids no longer move significantly, meaning the within-cluster variation is minimised. This iterative process ensures that the algorithm converges to a result, which might be a local optimum.

### Advantages of K-means
- **Efficiency**: K-means is computationally efficient.
- **Ease of interpretation**: The results of k-means clustering are easy to understand and interpret.

## Gaussian Mixture Models
Gaussian Mixture Models (GMM) are a probabilistic model for representing normally distributed subpopulations within an overall population. The model assumes that the data is generated from a mixture of several Gaussian distributions, each with its own mean and variance {cite}reynolds2009gaussian, mclachlan2004finite. GMMs are widely used for clustering and density estimation, as they provide a method for representing complex distributions through the combination of simpler ones.

### Why Gaussian Mixture Models for Clustering?
Gaussian Mixture Models are particularly powerful in scenarios where:
- **Soft clustering is needed**: Unlike K-means, GMM provides the probability of each data point belonging to each cluster, offering a soft classification and understanding of the uncertainties in our data.
- **Flexibility in cluster covariance**: GMM allows for clusters to have different sizes and different shapes, making it more flexible to capture the true variance in the data.

### Key Components of GMM
- **Number of Components (Gaussians)**: Similar to K in K-means, the number of Gaussians (components) is a parameter that needs to be set.
- **Expectation-Maximization (EM) Algorithm**: GMMs use the EM algorithm for fitting, iteratively improving the likelihood of the data given the model.
- **Covariance Type**: The shape, size, and orientation of the clusters are determined by the covariance type of the Gaussians (e.g., spherical, diagonal, tied, or full covariance).

### The EM Algorithm in GMM
The Expectation-Maximization (EM) algorithm is a two-step process:
- **Expectation Step (E-step)**: Calculate the probability that each data point belongs to each cluster.
- **Maximization Step (M-step)**: Update the parameters of the Gaussians (mean, covariance, and mixing coefficient) to maximize the likelihood of the data given these assignments.
This process is repeated until convergence, meaning the parameters do not significantly change from one iteration to the next.

### Advantages of GMM
- **Soft Clustering**: Provides a probabilistic framework for soft clustering, giving more information about the uncertainties in the data assignments.
- **Cluster Shape Flexibility**: Can adapt to ellipsoidal cluster shapes, thanks to the flexible covariance structure.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
# Acknowledgments
- This project is part of a GEOL0069: Artificial Intelligence for Earth Observation (AI4EO) module assignment taught in UCL Earth Sciences Department
