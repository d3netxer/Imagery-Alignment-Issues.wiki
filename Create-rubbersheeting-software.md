In this problem stretch you want to align two different imagery strips that have both been previously orthorectified. Both have been transformed using a polynomial transformation. 

Through past experience a linear stretch will not align one image the base image. It is estimated that a high number of tie points would be needed distributed along a grid to properly align the images together.

There are Point Detectors out there I believe can be do this.

[A Mathematical Comparison of Point Detectors](http://vision.ece.ucsb.edu/publications/04IVRMarco.pdf)

A good solution might be using OpenCV (Open Computer Vision).

[OpenCV Harris Corner Detection](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_feature2d/py_features_harris/py_features_harris.html)

possible implementation:

1. Have the software load both the imagery to be re-georectified and an imagery service
2. It would create a fishnet grid
3. for each cell in the grid it would detect corners and tie them together (it might have some additional logic to filter out the best tie points)
4. It would run a GDAL translate command with the tie points