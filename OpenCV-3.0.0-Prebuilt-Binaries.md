# Installing OpenCV
Note that the prebuilt binaries only support Visual Stdio 2012 and 2013, not 2010!  To use VS 2010 you need to compile OpenCV using Visual Studio 2010 (it's not that hard).

The OpenCV [Installation in Windows](http://docs.opencv.org/3.0.0/d3/d52/tutorial_windows_install.html) page includes instructions for "Installation by Using the Pre-Built Libraries".  However, I use the following closely related but slightly different steps as an alternative as they make it easier to have multiple versions of OpenCV installed and used at the same time.

### 1. Download Prebuilt Binaries and Source
**To Do**  
* Navigate to the OpenCV [Downloads](http://opencv.org/downloads.html) page and click "OpenCV for Windows" under Version 3.0.

**Results**  
You have the file c:\\Users\\_username_\\Downloads\\opencv-3.0.0.exe.  It is a 269MB download that includes not just the prebuilt binaries, but their source code as well.

### 2. "Install" OpenCV 
**To Do**  
* Run the opencv-3.0.0.exe file.
* Specify the "Extract to" directory as: c:\\

**Results**  
You have a folder c:\\opencv on your hard drive.  It is now "installed".  There appears to be no installation related changes to the registry.  Everything is under c:\\opencv.

### 3. Rename the opencv folder
This step is optional.

**To Do**  
* Rename C:\\opencv to c:\\opencv-3.0.0

**Results**  
I recommended this in case you eventually want to have multiple versions of OpenCV installed on your system.

The hierarchy of the folder is:

    c:\opencv-3.0.0
        \build
            \include
                \opencv
                \opencv2
                   opencv.hpp
            \x64
                \vc11
                \vc12
            \x86
                \vc11
                \vc12
        \sources
            more

Each of the vc11 and vc12 directories contain:

    \bin
        \opencv_world300.dll
        \opencv_world300d.dll
    \lib
        \opencv_ts300.lib
        \opencv_ts300d.lib
        \opencv_world300.lib
        \opencv_world300d.lib

The .dll and .lib files that end with "d" are debug versions.  The files without "d" at the end are release versions.  The functionality of all of the modules supported by pre-built binaries is included in the single easy to use "world" files.


### 4. Set the PATH variable
I recommend that you DO NOT do this!  The OpenCV website says you should because your application must be able to find the OpenCV dll's to run in Visual Studio.  However, if you want to have multiple versions of OpenCV installed later I recommend that you don't set the PATH variable from Windows.

Instead, I recommend setting it in Visual Studio project properties so that you can enable each project to use a different version of OpenCV.  Instructions are below.

# Using OpenCV in an Application
Now that OpenCV is installed you can make a Windows application.

### 1. Create a Project with source
**To Do**  
* Open Visual Studio and create a new project of type "Win32 Console Application".
* Check "empty project" on the Addional Options tab.
* Add a New Item, a C++ source file.
* Add some code.  A simple example is included below.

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
| C/C++, Additional Include Directories|C:\opencv-3.0.0\build\include |
| Linker, General, Additional Library Directories     | C:\opencv-3.0.0\build\x86\vc11\lib |
| Linker, Input, Additional Dependencies | opencv_ts300d.lib<br />opencv_world300d.lib<br /><br />or<br /><br />opencv_ts300.lib<br />opencv_world300.lib  |
| Debugging, Environment                 | PATH=C:\opencv-3.0.0\build\x86\vc11\bin;%PATH%      |

 	
**Result**  
Your app should work!

# Sample Code
```C++
#include <opencv2/opencv.hpp>

using namespace cv;

int main( int argc, char** argv )
{
    Mat myMat = Mat::eye(3, 3, CV_64F);
    std::cout << myMat;
}
```
	