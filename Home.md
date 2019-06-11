## Getting Started
First off, welcome to Bilby! This is my first foray into programming languages, and I hope you have fun! This wiki was created to help you install and write Bilby programs.

## Installing Bilby
Currently, Bilby is a Windows-only language. It was designed and compiled with Visual Studio, and I have not yet ported it to Linux or macOS. As stated on the README, Bilby is available as a C++ static library with an entry class that acts as an interface for external processes. There are four different library files, each one supporting a specific configuration:
* lib-x86/bilbylib-mt-gd.lib - Debug x86
* lib-x86/bilbylib-mt.lib - Release x86
* lib-x64/bilbylib-mt-gd.lib - Debug x64
* lib-x64/bilbylib-mt.lib - Release x64

The debug libraries may be useful if you plan on running Bilby inside of a C++ program, but since Bilby makes use of the BOOST libraries' math functions, I recommend using the release libraries in order to mitigate any performance issues.

Bilby was developed with version 1.68.0 of the BOOST libraries. Ensure that you have installed BOOST for the following Visual Studio configurations:
* Debug x86
* Release x86
* Debug x64
* Release x64


Here's how to set up a C++ environment to use the Bilby libraries:

1. Copy the bilbylib-dist folder into your Visual Studio solution folder.
2. Open the C++ project's properties, and navigate to C/C++ -> General
3. Ensure that Configuration is set to "All Configurations" and Platform is set to "All Platforms," then modify the Additional Include Directories setting to `$(SolutionDir)bilbylib-dist\include\;%(AdditionalIncludeDirectories)`:
![C/C++ Include](https://i.imgur.com/TuAOVR8.png)
4. Under Linker -> Input, you'll need to add the Bilby libraries to the Additional Dependencies field. Be sure to match each library file to the correct configuration/platform:
* Debug x86 - `$(SolutionDir)bilbylib-dist\lib-x86\bilbylib-mt-gd.lib;%(AdditionalDependencies)`
![](https://i.imgur.com/69h059o.png)
* Debug x64 - `$(SolutionDir)bilbylib-dist\lib-x64\bilbylib-mt-gd.lib;%(AdditionalDependencies)`
![](https://i.imgur.com/3VYoB0e.png)
* Release x86 - `$(SolutionDir)bilbylib-dist\lib-x86\bilbylib-mt.lib;%(AdditionalDependencies)`
![](https://i.imgur.com/0IwRXP6.png)
* Release x64 - `$(SolutionDir)bilbylib-dist\lib-x64\bilbylib-mt.lib;%(AdditionalDependencies)`
![](https://i.imgur.com/V1CFve0.png)
5. Now you can import the Entry class with `#include <entry.hpp>`. 