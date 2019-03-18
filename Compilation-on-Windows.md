This article contains detailed instructions to compile on Windows, including compiling and installing each dependency, just because each dependency seems to present their own challenges and their own installation instructions may be out of date or incomplete. These are instructions that rely on native tools, but there are likely other methods using tools like cygwin or mingw.

## Install git
If you do not have git installed, get the latest Windows installer from their [download page](http://luajit.org/download.html).

## Install Visual Studio 2017
If you do not have Visual Studio 2017 installed, get the installer from Microsoft [here](https://visualstudio.microsoft.com/downloads/). When prompted, download and install the latest Windows SDK from the installer, and ensure .NET Framework 4.0 is installed as well.

## Installing cmake
Lutherie Engine uses cmake to generate build files, and requires at least version 3.13. Thankfully, cmake distributes a simple to use installer, which can be downloaded from [https://cmake.org/download/](https://cmake.org/download/). Download and install the latest installer from their page.

## Install Vulkan
Download and install the latest SDKs and runtime environments from [https://vulkan.lunarg.com/sdk/home](https://vulkan.lunarg.com/sdk/home).

Press the Windows key and then type "environment variables", and click on the control panel option that comes up. Open the environment variables settings, and then add ```VULKAN_SDK``` as a user variable, with the path to the VulkanSDK install directory (usually ```C:\VulkanSDK\1.1.101.0```, adjusted for whatever version is current).

## Install LuaJIT
Open up a VS Tools command prompt (Windows Key, then type Command Prompt, right click Developer Command Prompt for VS 2017, run as administrator), and cd into your user directory by typing ```cd %UserProfile%``` into the console.
### Clone the git repository
Type ```git clone http://luajit.org/git/luajit-2.0.git``` into the console.

### Build LuaJIT 
Type ```cd luajit-2.0\src``` to get into the src directory of the repository. From here you can just type ```msvcbuild```, which will build the executable and the library into the same directory.

### Install LuaJIT
- Type ```mkdir "%ProgramFiles%\luajit\lua\jit"``` to make a new directory which matches the directory tree of the build files.
- Type ```copy luajit.exe "%ProgramFiles%\luajit"``` to copy the built executable to the top of our newly created installation directory. 
- Type ```copy lua51.* "%ProgramFiles%\luajit"``` to copy the built library files to our newly created folder. 
- Type ```copy jit\* "%ProgramFiles%\luajit\lua\jit"``` to copy the contents of the luajit-2.0\src\jit directory to the installation directory.
- Type ```mkdir "%ProgramFiles%\luajit\include"``` to create an include directory.
- Type ```copy *.h*" "%ProgramFiles%\luajit\include"``` to copy all header files into the include directory.

Press the Windows key and then type "environment variables", and click on the control panel option that comes up. Open the environment variables settings, and then add ```%ProgramFiles%\luajit``` to your system Path variable. 

## Installing GLFW
Open a new VS Command Terminal as administrator, navigate once again to your user profile directory using ```cd %UserProfile%```.

### Clone git repository
Type ```git clone https://github.com/glfw/glfw.git```

### Build and Install GLFW
- Type ```mkdir glfw\build```
- Type ```cd glfw\build``` to navigate to the newly created build directory in the repository.
- Type ```cmake ..``` to create the build files.
- Type ```cmake --build . --target INSTALL --config Release``` to build and install.

GLFW should now be installed in C:\Program Files(x86)\GLFW.

## Install Lutherie Engine
Open a new VS Command Terminal as administrator, navigate once again to your user profile directory using ```cd %UserProfile%```.

### Clone git repository
Type ```git clone https://github.com/nylonblonde/lutherie-engine```

### Build Lutherie Engine
We're going to use NMake to build things so that we don't have to mess around with the way VS studio wants to handle build directories for various release types.

- Type ```mkdir lutherie-engine\build```
- Type ```cd lutherie-engine\build```
- Type ```cmake -G"NMake Makefiles" -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=true -DLUA_LIBRARIES:STRING=lua51 -DLUA_LIBRARY_DIRS:PATH="%ProgramFiles%\luajit" -DLUA_INCLUDE_DIRS:PATH="%ProgramFiles%\luajit\include" -DGLFW_LIBRARIES:STRING=glfw3 -DGLFW_LIBRARY_DIRS:PATH="C:\Program Files (x86)\GLFW\lib" -DGLFW_INCLUDE_DIRS:PATH="C:\Program Files (x86)\GLFW\include" ..```, this is a fairly long command but it is important as we have to tell cmake where everything in installed and what it is all called. Don't forget the trailing ".."
- Type ```nmake```

Lutherie Engine can now be launched from ```lutherie.exe```