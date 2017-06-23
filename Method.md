#  Method of 3D Restoration
***
## Step 1 
  >  Find the informations of each pixels' features by SIFT(Scale-invariant feature transform) algorithm.
     
![](http://img.blog.csdn.net/20160828112739196)
Link of the codes： [SIFT](https://github.com/BerryZSZ/sw-sift.git)

Paper: D. G. Lowe, "Object recognition from local scale-invariant features," Proceedings of the Seventh IEEE International Conference on Computer Vision, Kerkyra, 1999, pp. 1150-1157 vol.2.
## Step 2
  >  Structure from Motion: Using the feature informations from Step 1, match the pixels of different images. Then, estimate the camera parameters and get Sparse reconstruction. Here, we use the Bundler algorithm.

Link of the codes: [Bundler](https://github.com/BerryZSZ/bundler_sfm.git)

## Step 3
  >  Multi-view Stereo Reconstruction: Based on the results from Step 2, get the Dense Reconstruction by PMVS(patch-based multi-view stereo) algorithm.

Link of the codes: [CMVS-PMVS](https://github.com/BerryZSZ/CMVS-PMVS.git)

## Step 4
  >  Remove the noise by Poisson Surface Reconstruction algorithm.

Link of the codes: [PoissionSR](https://github.com/BerryZSZ/PoissonRecon.git)
