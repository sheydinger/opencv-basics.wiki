# Obtain OpenCV Source from GitHub

The Itseez GitHub page contains all source for all versions of OpenCV.  Additionally you can download the contributed functionality.

_The pre-built binares for Windows for opencv-3.0.0 do not include binaries for Visual Studio 2010.  With a local copy of source from GitHub you can build opencv-3.0.0 and make applications using Visual Studio 2010._

### 1. Download OpenCV Source
Below you'll obtain a local copy of source for both the base opencv and opencv_contrib repositories.

**To Do**  
* Open a command prompt window.
* mkdir c:\opencv-fromGit
* cd c:\opencv-fromGit
* git clone https://github.com/Itseez/opencv.git
* git clone https://github.com/Itseez/opencv_contrib.git

**Results**  
The last two steps clone two different repositories to your system, including the main OpenCV modules and the extra modules, respectively.  The opencv.git clone is comparable to the source that you get when you download the pre-built Windows binaries.  Since a local Git clone contains all versions of a repository, the clones contain source for all versions of OpenCV.


### 2. Checkout version 3.0.0

The \opencv and \opencv_contrib directories contain checked out source for a specific version of OpenCV.  We want specifically 3.0.0.  To determine the versions of opencv and opencv_contrib that are available in the clone you can use the `git tag` git command.  Notably, the opencv_contrib clone includes only 3.0.0, 3.0.0-rc1 and 3.0.0-beta.  To checkout version 3.0.0 do the following:

**To Do**
* cd c:\opencv-fromGit\opencv
* git checkout 3.0.0
* cd c:\opencv-fromGit\opencv_contrib
* git checkout 3.0.0

**Results**

Note the resulting directory structure:

    c:\opencv-fromGit
        \opencv
            .git
            \3rdparty
            \include
            \modules
            \samples
                \android
                \cpp
                \data
                <more>
        \opencv_contrib
            .git
            \modules
            \samples

The modules included in the repositories for version 3.0.0 are:
* **opencv**: calib3d, core, cuda*, features2d, flann, hal, highgui, imgcodecs, imgproc, java, ml, objdetect, photo, python, shape, stitching, superres, ts, video, videoio, videostab, viz, world
* **opencv_contrib**: adas, aruco, bgsegm, bioinspired, ccalib, contrib_world, cvv, datasets, datasetstools, dpm, face, line_descriptor, matlab, optflow, reg, rgbd, saliency, stereo, structured_light, surface_matching, text, tracking, xfeatures2d, ximgproc, xobjdetect, xphoto

Compare these with [OpenCV 3.0.0 Documentation](http://docs.opencv.org/3.0.0/).

### 3. Create OpenCV.sln

Here we use CMAKE to create a Visual Studio solution file that tells Visual Studio how to compile OpenCV.  Below I suggest a best practice of using a path name for the resulting binaries that includes the version of Visual Studio, processor type (x86 or x64) and OpenCV version (3.0.0) for which the .sln file was generated.

**To Do**
* Open the CMAKE GUI and specify the following:
* - Where is the source code: C:/opencv-fromGit/opencv
* - Where to build the binaries: C:/opencv-fromGit/opencv/MyBuild_vs2010_x86_300
* - Press Configure.  Use the generator "Visual Studio 10 2010" and "default native compilers".
* Press Configure and wait.
* Change OPENCV_EXTRA_MODULES_PATH to c:\opencv-fromGit\opencv_contrib\modules.
* OPTIONAL: Check that the VTK_DIR file points to your local VTK binaries. 
* Press Configure (again).
* Press Generate.

_Note that the Itseez [Itseez Git page](https://github.com/Itseez) has an opencv_extra repository.  However, the OPENCV_EXTRA_MODULES_PATH field should point to opencv_contrib, not opencv_extra.  OpenCV apparently moves things around between versions._

After the first Configure step you only have BUILD_opencv_* fields for the main OpenCV modules.  You don't see BUILD_opencv_* for the extra modules until you specify the OPENCV_EXTRA_MODULES_PATH and configure the second time.

If you have downloaded and compiled the Visualization Toolkit you can also build the OpenCV viz module by providing the path in the VTK_DIR field.  

By default the configuration does NOT build the convenient opencv_world, rather building all modules independently.  I have the VTK and compile the viz module, and the opencv_world build doesn't appear to work when using the viz module so I recommend not selecting BUILD_opencv_world.

**Results**
You should have a file c:\opencv-fromGit\MyBuild_vs2010_x86_300\OpenCV.sln.  Though you have cloned two repositories, opencv and opencv_contrib, the single OpenCV.sln is sufficient to compile from both repositories.


### 4. Compile OpenCV in Visual Studio

**To Do**
* Open Visual Studio Express 2010.
* File > Open project/Solutoin > C:\opencv-fromGit\opencv\MyBuild_vs2010_x86_300\OpenCV.sln.
* Right click on the ALL_BUILD project and choose Build.  Do this for both Debug and Release modes.