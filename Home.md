Current aim is to correlate the velodyne LIDAR data with the images. For this:
* Work with a couple of files, for eg:, drive_0017, in http://www.cvlibs.net/datasets/kitti/raw_data.php
* Download the [python tools](https://github.com/utiasSTARS/pykitti) to parse the raw datasets
  * Additional python libraries (numpy, pyplot etc) may need to be installed as needed.
* See Figure 4 in the [paper](http://www.cvlibs.net/publications/Geiger2013IJRR.pdf) for explanation about the directory structure of the extracted zip file
  * We want to correlate the data in the velodyne_points directory with images in any of the 4 image directories.
  * Note that the 4 images are from 4 different cameras but have very similar images. For rough correlations, we can look at any of the 4 images.

In each drive "zip" file, there are about 100+ "frames" of data. 
* Each "frame" of data has 4 images from the 4 cameras
* It also has a velodyne LIDAR "sweep" centered around that timestamp. Note that the LIDAR is continuously spinning and gathering data but the camera images are captured once during that spin. Data from one "sweep" is captured in a `.bin` file
* Data from the `.bin` file is in the form of an array of 4 values, `x,y,z` co-ordinates and a 4th "reflectance" value. There are about 120000 3D points in each sweep. 

From the python tools, use the `raw.py` file to look at the data.>  As it is the file shows 4 camera images from a single timestamp  and also has a scatter plot for the velodyne data for that timestamp. Since 120000 points are too many, it subsamples the velodyne data for the scatter plot by a factor of 100.

It is easy to change the script
* to process any of the zip files
* to change the frame number indexing to look at any of the 100+ frames
* to change the velodyne subsampling to look at more data if necessary.

Objective: 
> Visualize the velodyne data and correlate it against the corresponding image from the cameras. For eg:, if we see a car ahead in the intersection in drive_0017 file, the velodyne data must somehow show the same car ahead of you with appropriate `x,y,z` distance measurements.
