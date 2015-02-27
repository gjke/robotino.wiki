On the example of the function block "NN" it is shown how to start using the FANN library and build the function block so that it can be used in Robotino View.

## Prerequisites
* MS Visual Studio 2010
* FANN ([download](http://leenissen.dk/fann/wp/download/))
* CMake ([download](http://www.cmake.org/download/))
* Robotino View API ([download](http://doc.openrobotino.org/download/RobotinoView/robview2_api_current.php))

## Let's go
1. Download as a [zip file](https://github.com/gjke/robotino/archive/master.zip) the whole repository or pull the folder "opencvredobject.unit" to your local repository
2. Open CMake. In the field "Where is the source code" write the path to the "plugin"-subfolder. The field "Where to build the binaries" is self explaining. Press "Configure" and then "Generate".
3. Now go to your "Where to build the binaries" and open the Visual Studio solution unit_robview_myfunctionblocks_nn.sln
4. Go to _Project->Properties->C/C++->Additional Include Directories_. Add there **C:\FANN\src\include**
5. Go to _Project->Properties->Linker->Additional Library Directories_. Add there **C:\Fann\bin**
6. Go to _Project->Properties->Linker->Input->Additional Dependencies_. Add there **fannfloatd.lib** 

    Notice: It is assumed that you installed the FANN library to C:\Fann
7. Now you should be able to build the solution!
8. If there were no mistakes, go to the function block manager (part of the Robotino View API) and add the function block to the list. Now it should be available in Robotino View  
