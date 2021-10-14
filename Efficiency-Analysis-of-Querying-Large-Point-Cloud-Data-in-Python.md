# Efficiency Analysis of Querying Large Point-Cloud Data in Python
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

