#  Method of 3D Restoration
***
## Step 1 
  >  Find the informations of each pixels' features by SIFT(Scale-invariant feature transform) algorithm.
## Step 2
  >  Structure from Motion: Using the feature informations from Step 1, match the pixels of different images. Then, estimate the camera parameters and get Sparse reconstruction. Here, we use the Bundler algorithm.
## Step 3
  >  Multi-view Stereo Reconstruction: Based on the results from Step 2, get the Dense Reconstruction by PMVS(patch-based multi-view stereo) algorithm.
## Step 4
  >  Remove the noise by Poisson Surface Reconstruction algorithm.