# Background

There are plenty of examples online about installing OpenCV and compiling, but they get out of date (and often don't include a date), don't apply under the conditions I want, they tell you to put something in your "such and such" directory but don't tell you explicitly where or what that is, leaving you wondering what to do.  So, here's another writeup that I hope helps.  If it isn't clear let me know!

## Assumptions
* Version: **OpenCV 3.0.0**
* Compiler: **Visual Studio 2010, 2012, or 2013**
* OS: **Windows 7**
* Date of writing: **September 2015**

## Prerequisites
* Install one of Visual Studio 2010, 2012, or 2013.

## Your Options
There are at least three ways that you can use OpenCV 3.0.0 on Windows:

1. Use the precompiled binaries for OpenCV version 3.0 from the [Downloads Page](http://opencv.org/downloads.html).  You can then start writing OpenCV code right away!  But, the precompiled binaries for version 3.0.0 only support Visual Studio 2012 (vc11) or Visual Studio 2013 (vc12), not 2010.  Also, you don't get to use the visualization module or extras.

Details for these options are provided below.


## OpenCV 3.0.0 Support for Visual Studio
