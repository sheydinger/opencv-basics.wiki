# Obtain OpenCV Source from GitHub

The Itseez GitHub page contains all source for all versions of OpenCV.  Additionally you can download the contributed functionality.

_The pre-built binares for Windows for opencv-3.0.0 do not include binaries for Visual Studio 2010.  With a local copy of source from GitHub you can build opencv-3.0.0 and make applications using Visual Studio 2010.  The instructions below have been tried with VS2010, 2012, and 2015.  2012 and later are believe to work well.  VS2010 had some compile errors (somewhat easy to fix) with a few of the contributed modules, but otherwise worked._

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

# Compile OpenCV

### 1. Create OpenCV.sln

Here we use CMAKE to create a Visual Studio solution file that tells Visual Studio how to compile OpenCV.  Below I suggest a best practice of using a path name for the resulting binaries that includes the version of Visual Studio, processor type (x86 or x64) and OpenCV version (3.0.0) for which the .sln file was generated.

**To Do**
* Open the CMAKE GUI and specify the following:
* - Where is the source code: C:/opencv-fromGit/opencv
* - Where to build the binaries: C:/opencv-fromGit/opencv/MyBuild_vs2010_x86_300
* - Press Configure.  Use the generator "Visual Studio 10 2010" and "default native compilers".
* Change OPENCV_EXTRA_MODULES_PATH to c:\opencv-fromGit\opencv_contrib\modules.
* OPTIONAL: Check that the VTK_DIR file points to your local VTK binaries IF you have downloaded and compiled the Visualization Toolkit.
* Press Configure (again).
* Press Generate.

**Important Notes**
* _Note that the Itseez [Itseez Git page](https://github.com/Itseez) has an opencv_extra repository.  However, the OPENCV_EXTRA_MODULES_PATH field should point to opencv_contrib, not opencv_extra.  OpenCV apparently moves things around between versions._

* Some steps of using CMAKE can be problematic if you are behind a proxy, specifically if you see messages relating to downloading IPPV (Intel Integrated Performance Primatives).  The problems go away if you are connected straight to the internet, not behind a proxy.

* After the first Configure step you only have BUILD_opencv_* fields for the main OpenCV modules.  You don't see BUILD_opencv_* for the extra modules until you specify the OPENCV_EXTRA_MODULES_PATH and configure the second time.

* If you have downloaded and compiled the Visualization Toolkit you can also build the OpenCV viz module by providing the path in the VTK_DIR field.  Most likely it will be blank.  That's OK, you just won't be able to use the viz module to render 3D scenes.

* By default the configuration does NOT build the convenient opencv_world, rather building all modules independently.  I have the VTK and compile the viz module, and the opencv_world build doesn't appear to work when using the viz module so I recommend not selecting BUILD_opencv_world.

* The CMAKE variable CMAKE_INSTALL_PREFIX indicates where OpenCV will be "installed", C:/opencv-fromGit/opencv/MyBuild_VS12_2013_x86_300/install.

**Results**  
You should have a file c:\opencv-fromGit\MyBuild_vs2010_x86_300\OpenCV.sln.  Though you have cloned two repositories, opencv and opencv_contrib, the single OpenCV.sln is sufficient to compile from both repositories.


### 2. Compile OpenCV in Visual Studio

I've compiled source from Git using VS2010 and VS2013.  There are some compile errors when using VS2010 to compile the extra modules.  The build works flawlessly with VS2013.

**To Do**  
* Open Visual Studio Express 2010.
* File > Open project/Solutoin > C:\opencv-fromGit\opencv\MyBuild_vs2010_x86_300\OpenCV.sln.
* Right click on the ALL_BUILD project and choose Build.  Do this for both Debug and Release modes.

**Results**  
The build produces the following:
* .lib Files - c:\opencv-fromGit\opencv\MyBuild_vs2010_x86_300\lib\Release and \Debug.  See a list below.
* .dll Files - c:\opencv-fromGit\opencv\MyBuild_vs2010_x86_300\bin\Release and \Debug.
* .exe files - c:\opencv-fromGit\opencv\MyBuild_vs2010_x86_300\bin\Release and \Debug.

However, we won't be using the files from these locations and instead will rely on the "install" location.

### 3. "Install" OpenCV

To use OpenCV you should "install" it, which for OpenCV (and most other projects that I've used and compiled with CMAKE) that all of the .lib, .dll and include files are collected and copied to a suitable directory structure.

The location of the "install" directory is provided by the CMAKE variable CMAKE_INSTALL_PREFIX and defaulted to C:/opencv-fromGit/opencv/MyBuild_VS12_2013_x86_300/install.

**To Do**  
* In Visual Studio, right click on the INSTALL project and choose Build.  Repeat for both Debug and Install builds.

**Results**  
"Building" the INSTALL project means the files are copied to the location specified by CMAKE_INSTALL_PREFIX.  The resulting directory structure includes:

    c:\opencv-fromGit\opencv\MyBuild_vs2010_x86_300\install
        \bin
        \etc
        \include
            \opencv
            \opencv2
                \opencv.hpp
        \x86
            \vc10
                \lib
                    \*.lib
                \bin
                    \*.dll

The opencv.hpp file, *.lib and *.dll files are what Visual Studio needs to find to run an OpenCV application.


# Create an OpenCV Application

Now that OpenCV is installed you can make a Windows application.

### 1. Create a Project with source
**To Do**  
* Open Visual Studio and create a new project of type "Win32 Console Application".
* Check "empty project" on the Addional Options tab.
* Add a New Item, a C++ source file.

**Results**  
You have an OpenCV application that won't build or run.

### 2. Modify the Project Properties
**To Do**  
* Right click on the project in the File Explorer window in Visual Studio.
* Choose the tabs and properties as shown below and provide the information into the Additional Settings column.
* Run your app.

**WARNING** Change x86 to x64 for 64-bit builds, vc11 to vc12 for Visual Studio 2013, and pick the release or debug lib files as appropriate.


| Property       | Additional Setting          |
| ------------- |------------|
| C/C++, Additional Include Directories|C:\opencv-3.0.0-fromGit\opencv\MyBuild_vs2010_x86_300\install\include |
| Linker, General, Additional Library Directories     | C:\opencv-3.0.0-fromGit\opencv\MyBuild_vs2010_x86_300\install\x86\vc11\lib |
| Linker, Input, Additional Dependencies | Copy the names of all of the *.lib files from the table below from either the debug or release column, as appropriate |
| Debugging, Environment                 | PATH=C:\opencv-3.0.0-fromGit\opencv\MyBuild_vs2010_x86_300\install\x86\vc11\bin;%PATH%      |


| Debug | Release |
| ------------- |------------|
| opencv_aruco300d.lib<br />opencv_bgsegm300d.lib<br />opencv_bioinspired300d.lib<br />opencv_calib3d300d.lib<br />opencv_ccalib300d.lib<br />opencv_core300d.lib<br />opencv_datasets300d.lib<br />opencv_dpm300d.lib<br />opencv_face300d.lib<br />opencv_features2d300d.lib<br />opencv_flann300d.lib<br />opencv_hal300d.lib<br />opencv_highgui300d.lib<br />opencv_imgcodecs300d.lib<br />opencv_imgproc300d.lib<br />opencv_line_descriptor300d.lib<br />opencv_ml300d.lib<br />opencv_objdetect300d.lib<br />opencv_optflow300d.lib<br />opencv_photo300d.lib<br />opencv_reg300d.lib<br />opencv_rgbd300d.lib<br />opencv_saliency300d.lib<br />opencv_shape300d.lib<br />opencv_stereo300d.lib<br />opencv_stitching300d.lib<br />opencv_superres300d.lib<br />opencv_surface_matching300d.lib<br />opencv_text300d.lib<br />opencv_tracking300d.lib<br />opencv_ts300d.lib<br />opencv_video300d.lib<br />opencv_videoio300d.lib<br />opencv_videostab300d.lib<br />opencv_xfeatures2d300d.lib<br />opencv_ximgproc300d.lib<br />opencv_xobjdetect300d.lib<br />opencv_xphoto300d.lib<br /> | opencv_aruco300.lib<br />opencv_bgsegm300.lib<br />opencv_bioinspired300.lib<br />opencv_calib3d300.lib<br />opencv_ccalib300.lib<br />opencv_core300.lib<br />opencv_datasets300.lib<br />opencv_dpm300.lib<br />opencv_face300.lib<br />opencv_features2d300.lib<br />opencv_flann300.lib<br />opencv_hal300.lib<br />opencv_highgui300.lib<br />opencv_imgcodecs300.lib<br />opencv_imgproc300.lib<br />opencv_line_descriptor300.lib<br />opencv_ml300.lib<br />opencv_objdetect300.lib<br />opencv_optflow300.lib<br >opencv_photo300.lib<br />opencv_reg300.lib<br />opencv_rgbd300.lib<br />opencv_saliency300.lib<br />opencv_shape300.lib<br />opencv_stereo300.lib<br />opencv_stitching300.lib<br />opencv_superres300.lib<br />opencv_surface_matching300.lib<br />opencv_text300.lib<br />opencv_tracking300.lib<br />opencv_ts300.lib<br />opencv_video300.lib<br />opencv_videoio300.lib<br />opencv_videostab300.lib<br />opencv_xfeatures2d300.lib<br />opencv_ximgproc300.lib<br />opencv_xobjdetect300.lib<br />opencv_xphoto300.lib |
| opencv_viz300d.lib| opencv_viz300.lib|

Note: Only include the viz lib files if you have actually downloaded and compiled the Visualization Toolkit and further built opencv_viz300.lib or opencv_viz300d.lib.

**Result**  
Your app should work!

**Alternate**  
Alternatively, you may have chosen to build opencv without opencv_contrib.  Instead of the full list of *.lib files above, you will only have the *.lib files in the table below.  If you haven't built the contributed modules then you should only add the shortened list of *.lib files to your Visual Studio application project.

| Debug | Release |
| ------------- |------------|
| opencv_calib3d300d.lib<br >opencv_core300d.lib<br >opencv_features2d300d.lib<br >opencv_flann300d.lib<br >opencv_hal300d.lib<br >opencv_highgui300d.lib<br >opencv_imgcodecs300d.lib<br >opencv_imgproc300d.lib<br >opencv_ml300d.lib<br >opencv_objdetect300d.lib<br >opencv_photo300d.lib<br >opencv_shape300d.lib<br >opencv_stitching300d.lib<br >opencv_superres300d.lib<br >opencv_ts300d.lib<br >opencv_video300d.lib<br >opencv_videoio300d.lib<br >opencv_videostab300d.lib | opencv_calib3d300.lib<br >opencv_core300.lib<br >opencv_features2d300.lib<br >opencv_flann300.lib<br >opencv_hal300.lib<br >opencv_highgui300.lib<br >opencv_imgcodecs300.lib<br >opencv_imgproc300.lib<br >opencv_ml300.lib<br >opencv_objdetect300.lib<br >opencv_photo300.lib<br >opencv_shape300.lib<br >opencv_stitching300.lib<br >opencv_superres300.lib<br >opencv_ts300.lib<br >opencv_video300.lib<br >opencv_videoio300.lib<br >opencv_videostab300.lib |




