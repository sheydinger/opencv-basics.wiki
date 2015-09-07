# Installing OpenCV
The OpenCV [Installation in Windows](http://docs.opencv.org/3.0.0/d3/d52/tutorial_windows_install.html) page includes instructions for "Installation by Using the Pre-Built Libraries".  However, I use the following closely related but slightly different steps as an alternative.

As an active community OpenCV changes rapidly.  I've found that I need to have multiple versions installed at once, primarily to keep old code working since things seem to move around a lot between versions.  Thus, I've interjected some suggestions beyond those provided on the OpenCV website that suggest ways of working better with multiple projects that depend on different versions of OpenCV on your system.

### 1. Download Prebuilt Binaries and Source
**To Do**  
* Navigate to the OpenCV [Downloads](http://opencv.org/downloads.html) page and click "OpenCV for Windows" under Version 3.0.

**Results**  
You have the file c:\\Users\\_username_\\Downloads\\opencv-3.0.0.exe.  It is a 269MB download.

### 2. Install the OpenCV 
**To Do**  
* Run the opencv-3.0.0.exe file.
* Specify the "Extract to" directory as: c:\\

**Results**  
You have a folder c:\\opencv on your hard drive.

### 3. Rename the opencv folder
This step is optional.

**To Do**  
* Rename C:\\opencv to c:\\opencv-3.0.0

**Results**  
Your OpenCV folder is now specific to the version of OpenCV you just installed.  I recommended this in case you eventually want to have multiple versions of OpenCV installed on your system.

The hierarchy of the folder is:


<ul>
<li>c:\\opencv-3.0.0</li>

  <ul>
  <li>
    \build
  </li>
  </ul>

</ul>
  
  
\x64  


### 4. Set the PATH variable
I recommend that you DO NOT do this!  The OpenCV website says you should because your application must be able to find the OpenCV dll's to run in Visual Studio.  However, if you want to have multiple versions installed later I recommend that you don't set the PATH variable from Windows.  Instead, I recommend setting it in Visual Studio.

Of course, you may choose to use the OpenCV website recommended workflow and change the path.
