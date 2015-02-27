On the example of the function block "OpenCVRedObject" it is shown how to start using the openCV library and build the function block so that it can be used in Robotino View.
## Prerequisites ## 
* MS Visual Studio 2010
* OpenCV ([download](http://opencv.org/downloads.html))
* CMake ([download](http://www.cmake.org/download/))
* Robotino View API ([download](http://doc.openrobotino.org/download/RobotinoView/robview2_api_current.php))

## Let's go
1. Download as a [zip file](https://github.com/gjke/robotino/archive/master.zip) the whole repository or pull the folder "opencvredobject.unit" to your local repository
2. Open CMake. In the field "Where is the source code" write the path to the "plugin"-subfolder. The field "Where to build the binaries" is self explaining. Press "Configure" and then "Generate".
3. Now go to your "Where to build the binaries" and open the Visual Studio solution unit_robview_myfunctionblocks_opencvredobject.sln
4. Go to _Project->Properties->C/C++->Additional Include Directories_. Add there C:\opencv\build\include
5. Go to _Project->Properties->Linker->Additional Library Directories_. Add there C:\opencv\build\x86\vc10\lib
6. Go to _Project->Properties->Linker->Input->Additional Dependencies_. Add there **opencv_core2410d.lib**, **opencv_imgproc2410d.lib**, **opencv_photo2410d.lib**

    Notice: It is assumed that you are using OpenCV v. 2.4.10 and you installed it to C:\opencv
7. Now you should be able to build the solution!
8. If there were no mistakes, go to the function block manager (part of the Robotino View API) and add the function block to the list. Now it should be available in Robotino View  
 

