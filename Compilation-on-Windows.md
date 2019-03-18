This article contains detailed instructions to compile on Windows, including compiling and installing each dependency. These are instructions that rely on native tools, but there are likely other methods using tools like cygwin or 

## Install git
If you do not have git installed, get the latest Windows installer from their [download page](http://luajit.org/download.html).

## Installing cmake
Lutherie Engine uses cmake to generate build files, and requires at least version 3.13. Thankfully, cmake distributes a simple to use installer, which can be downloaded from [https://cmake.org/download/](https://cmake.org/download/). Download and install the latest installer from their page.

## Install Visual Studio 2017
If you do not have Visual Studio 2017 installed, get the installer from Microsoft [here](https://visualstudio.microsoft.com/downloads/). When prompted, download and install the latest Windows SDK from the installer, and ensure .NET Framework 4.0 is installed as well.

## Install LuaJIT
Open up a VS Tools command prompt (Windows Key, then type Command Prompt, right click Developer Command Prompt for VS 2017, open as administrator), and cd into your user directory by typing ```cd %UserProfile%``` into the console.
### Clone the git repository
Type ```git clone http://luajit.org/git/luajit-2.0.git``` into the console.

### Build LuaJIT 
Type ```cd luajit-2.0\src``` to get into the src directory of the repository. From here you can just type ```msvcbuild```, which will build the executable and the library into the same directory.

### Install LuaJIT
Type ```mkdir %ProgramFiles%\luajit``` to make a new directory where the installation files can go.
Type ```copy luajit.exe %ProgramFiles%\luajit``` to copy the built executable to our newly created folder. 
Type ```copy lua51.dll %ProgramFiles%\luajit``` to copy the built library to our newly created folder. 
Type ```mkdir %ProgramFiles%\luajit\lua``` then ```mkdir %ProgramFiles%\luajit\lua\jit``` to match the directory tree of the build files. 
Type ```copy jit\* %ProgramFiles%\luajit\lua\jit``` to copy the contents of the luajit-2.0\src\jit directory to the installation directory.

Press the Windows key and then type "environment variables", and click on the control panel option that comes up. Open the environment variables settings, and then add ```%ProgramFiles%\luajit``` to your Path variable. You should now be able to run luajit just as a ```luajit``` command from any new command terminal.