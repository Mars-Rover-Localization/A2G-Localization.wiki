## Description
To calculate the camera position from corresponding point pairs, we need to obtain the object space coordinate of the corresponding image pixel.

## Data Preparation
* Point cloud data. It is easily obtained from routines such as Structure From Motion, and should be preprocessed to numpy array.
* Transformation matrix between the orthophoto pixel coordinate and the coordinate system the point cloud data use. Normally the orthophoto is generated directly from point cloud, and the transformation matrix can be extracted from the orthophoto metadata with various libraries such as [GDAL](https://gdal.org).

## Environment
Following libraries will be used:
* numpy
* scikit-learn
* scipy

## Implementation
In our scenario, two steps will be performed:
* Transform image pixel coordinate <img src="https://render.githubusercontent.com/render/math?math=(x, y)"> to object space coordinate <img src="https://render.githubusercontent.com/render/math?math=(X, Y)">.

```
X = geotransform[0] + geotransform[1] * y + geotransform[2] * x
Y = geotransform[3] + geotransform[4] * y + geotransform[5] * x
```
* Querying the point cloud data for point <img src="https://render.githubusercontent.com/render/math?math=(X_{pc}, Y_{pc}, Z_{pc})"> where <img src="https://render.githubusercontent.com/render/math?math=(X_{pc}, Y_{pc})"> is closest to <img src="https://render.githubusercontent.com/render/math?math=(X, Y)">, the returned point is the object space coordinate of the corresponding image pixel.

Four methods are illustrated here:
### Straightforward Brute Force
Using numpy only, iterate through the point cloud and calculate distance row by row.
```
distance = np.fromfunction(lambda i, j: (pointcloud[i, 0] - X) ** 2 + (pointcloud[i, 1] - Y) ** 2, (pointcloud.shape[0], 1), dtype=int)
nearest_point_index = np.argmin(distance)
```

### Vectorized
Vectorize the brute force method.
```
distance = np.sum((pointcloud - np.array([[X, Y]]) ** 2, axis=1)
nearest_point_index = np.argmin(distance)
```

### SciPy Optimized
SciPy have a [`cdist()` method](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.cdist.html) which calculate Euclidean distance between two set of points efficiently, we use this method to replace distance calculations.
```
from scipy.spatial import distance as dst

distance = dst.cdist(pointcloud, np.array([[X, Y]]))
nearest_point_index = np.argmin(distance)
```

### KDTree Optimized
This implementation uses `sklearn.neighbors` class. A tree structure which is more efficient for querying will be built.
```
from sklearn.neighbors import NearestNeighbors

neighbor = NearestNeighbors(n_neighbors=1)
neigh.fit(pointcloud)
nearest_point_index = neigh.kneighbors(np.array([[X, Y]]), 1, return_distance=False)[0][0]
```

## Performance Comparison
To perform the test, an image point randomly chosen was transformed to object space coordinate. The program than query the point cloud for this point.

The testing environment is Python 3.9.2; Windows 11 Pro; Intel&reg;Core&trade;i9-10900K CPU; NVIDIA GeForce RTX 3080 GPU; 64 GB RAM.

The testing data is a `.ply` point cloud file containing approximately 19 million points, generating from SFM routine.

The time profiler uses `time.perf_counter()` in Python standard library.

| Method | Time (ms) |
| --- | --- |
| Brute Force | 387.2004 |
| KDTree (building tree then query) | 15782.3263 |
| KDTree (query only) | 7.0397 |
| Vectorized | 415.7987 |
| scipy cdist | 212.5473 |

## Analysis
* The methods involving calculation in `numpy`, whether using brute force or vectorized approach, have similar and average performance.
* The method using `cdist()` has a good acceleration comparing to `numpy` implemented methods.
* The KDTree method spends much time building the tree structure, making it extremely slow for single-point query. However, if the aim is to query multiple (more than approximately 60, in this scenairo) points at a time, it will be the overall fastest method since each query spends only around 7 ms in our test. Hence, our project use this implementation.

## Conclusion
* For single point query, implementation using `scipy.spatial.distance.cdist()` has the overall best performance
* For large point set query, implementation using KDTree has a significant edge over all other methods based on KNN algorithm.

There also exists some libraries such as [Faiss](https://github.com/facebookresearch/faiss) as well as some GPU implementation, which will outperform our implementation demonstrated here in ideal conditions. For dependency issues they are not included in this test or project. If you have some better idea about efficient point cloud querying, feel free to contact us.