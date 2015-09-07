# Background

There are plenty of examples online about installing OpenCV and compiling, but they get out of date (and often don't include a date so you don't even know you're reading something old), don't apply under the conditions I want, tell you to put something in your "such and such" directory but don't tell you explicitly where or what that is, leaving you wondering what to do, etc.  So, here's another writeup that I hope helps.  If it isn't clear let me know!

## Assumptions
* Version: **OpenCV 3.0.0**
* Compiler: **Visual Studio 2010, 2012, or 2013**
* OS: **Windows 7**
* Date of this writing: **September 2015**

Before proceeding you should obtain Visual Studio from the [Microsoft Download Center](http://www.microsoft.com/en-us/download/windows.aspx).  For reference see the Visual Studio [version history](https://en.wikipedia.org/wiki/Microsoft_Visual_Studio#History).  (I use Visual Studio Express 2010.)

## Options for Getting OpenCV 3.0.0
There are at least three ways that you can use OpenCV 3.0.0 on Windows:

### Precompiled Binaries
Precompiled binaries for OpenCV version 3.0 are available on the [OpenCV Downloads Page](http://opencv.org/downloads.html).  With them you can start writing OpenCV code right away, but your functionality has some limitations.  The OpenCV Tutorials > Introduction to OpenCV > [Installation in Windows](http://docs.opencv.org/3.0.0/d3/d52/tutorial_windows_install.html) page provides instructions for installation using the prebuilt binaries.

**Included**
* Binaries for Visual Studio 2012 (vc11) or Visual Studio 2013 (vc12) only.
* Binaries for Debug and Release modes.
* Binaries for 32-bit and 64-bit applications.

**Excluded**
* Support for the OpenCV visualization module.
* Support for the OpenCV contributed modules.
* Binaries for Visual Studio 2010.

### Compile From Source (Simple Method)

When you click "OpenCV for Windows" from the OpenCV [Downloads](http://opencv.org/downloads.html) page you get the prebuilt binaries plus OpenCV source for some, but not all, OpenCV modules.  Compiling from source enables you to step into OpenCV source code when testing your applications and to compile with Visual Studio 2010.  Also, you can build the visualization module (if you have also have downloaded and built the Visualization Toolkit, VTK) that doesn't come with the prebuilt binaries.

The OpenCV Tutorials > Introduction to OpenCV > [Installation in Windows](http://docs.opencv.org/3.0.0/d3/d52/tutorial_windows_install.html) page provides instructions for building from source in addition to using the prebuilt binaries.

**Included**
* Ability to build OpenCV binaries using Visual Studio 2010.
* Ability to build the visualization module.

**Excluded**
* Support for OpenCV contributed modules

### Compile From Source (Clone Source from Git)
This is the way to go if you really want to be an OpenCV power user.  The full download of OpenCV can be found on github at [Itseez](https://github.com/Itseez).  This is the most powerful way of using OpenCV, but also takes the most effort to get working (although it isn't much harder than the other "Compile from Source" options).

Most significantly, the Itseez page has multiple repositories including "opencv" (the basics) and "opencv-contrib" (the contributed functionality).  A clone of the OpenCV repository contains ALL versions of OpenCV so once you have cloned it you must "checkout" the 3.0.0 tag locally.  Then you can build OpenCV 3.0.0.

**Included**
* Everything.

**Excluded**
* Nothing.


## Requirements & Prerequisites
* Install one of Visual Studio 2010, 2012, or 2013.

### 32-bit vs. 64-bit Applications
Visual Studio Express versions appear to support only 32-bit applications.  You'll need a full version to make 64-bit apps.  I only make 32 bit apps and haven't had any problems.

### OpenCL Support
If you step into some of the OpenCV source you'll see it try to use OpenCL.  You'll want an up to date laptop to use OpenCL.

### OpenCV viz Module
The viz module uses the Visualization Toolkit (VTK) to do 3D rendering.  The precompiled binaries don't include support for the viz module.  You'll need to download the VTK and compile OpenCV from source to use the viz module.

If you want to use the 




## OpenCV 3.0.0 Support for Visual Studio