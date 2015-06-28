### Requirements

These tools will be required to set up this project:

- [CMake](http://www.cmake.org/) 3.2.1 or newer
- [git](http://git-scm.com/)
- [Python 2.7+ or 3.4+](https://www.python.org/downloads/) - Required to build Clang/LLVM
- One of the following building methods:
    - GNU make **(UNIX/MAC)**
    - Visual Studio 2013 or newer **(WIN)**
    - Xcode **(MAC)**
    - CLion **(UNIX/MAC/WIN)** (Uses Cygwin on windows, which will causing difficulties putting the project together with its dependencies)

#### NOTICE: Since setting up this project will take a long time (compilation of several large projects is required), please make sure all components are compiled with similar compilation profiles. 
####**x86 (32-bit) Debug builds are recommended.**

### Gather the LLVM/Clang source code

This project requires a modified build of LLVM/Clang, follow these instructions to retrieve the LLVM/Clang source code.
Versions of LLVM/Clang that are provided by package managers are not sufficient.

1. Select a directory in which you want to hold the LLVM/Clang source code.
2. Clone the LLVM repository: `git clone https://github.com/llvm-mirror/llvm.git`
3. Go into the `llvm/tools` directory
4. Clone the Clang repository: `git clone https://github.com/llvm-mirror/clang.git`
5. Go into the `clang` directory
6. Using the [patch](http://en.wikipedia.org/wiki/Patch_%28Unix%29) tool, apply the following patch: [https://gist.github.com/Kiskae/8c6bce9cf7f952a327b4](https://gist.github.com/Kiskae/8c6bce9cf7f952a327b4)
- *`patch` is normally included with all git tools in some way*
7. Go back to the root `llvm` directory and go into the `projects` directory.
8. Clone the Compiler-RT repository: `git clone https://github.com/llvm-mirror/compiler-rt.git`

### Building LLVM/Clang

Build the LLVM/Clang project using CMake and the building environment of your choice, but be aware of the following things:

1. The building directory (Text field for CMake GUI, location in which `cmake` is run for the CMake CLI) cannot be the same directory as the source directory.
2. If the `make` tool is available, it is recommended to use this tool to build the LLVM/Clang project, since it can be parallelized using the `-j <number of cores>` argument.
3. The `CLANG_EXPORT_TARGETS` option needs to be enabled. 
    If the CMake GUI is used this will be available as a toggleable option after running the `configure` step, it needs to be done before the `generate` step is executed.
    If the commandline is used, the argument `-DCLANG_EXPORT_TARGETS:BOOL=ON` needs to be specified when executing the `cmake` command.
4. The project will need to be 'installed' to the host environment, this is controlled through the `CMAKE_INSTALL_PREFIX` option. If the user has a specific directory in which LLVM/Clang should be installed, it should be specified in the same way the `CLANG_EXPORT_TARGETS` option is specified.

    *This is required on **Windows**, since the default installation location (Program Files) is a protected directory*
    
5. On windows it is recommended to disable `LLVM_BUILD_RUNTIME` since it is a component that can easily cause issues during compilation and is not a required feature for this project. The commandline argument to disable it is `-DLLVM_BUILD_RUNTIME:BOOL=OFF`.

Example cmake command executed in a build directory adjacent to the `llvm` source directory:

`cmake -G "Unix Makefiles" -DCLANG_EXPORT_TARGETS:BOOL=ON -DCMAKE_INSTALL_PREFIX:PATH="/usr/local" ../llvm`

**Beware**: The CppTool project can only be linked with a version of LLVM/Clang that was built using the same building profile (Debug or Release). Please pay attention to these settings before building the project.

Finally build and install the projects, this will take a large amount of time.

- For `make`, this is done by running `make install`
- For Visual Studio, the install target exists as a utility project in `CMakePredefinedTargets/INSTALL`, building this project will execute the install target.

After going through these instructions a fully functional build of LLVM/Clang will be available at the specified (or default, if no install prefix was specified) location.

### Setting up Google Protocol Buffers
On **Unix/Mac** there is likely a `protobuf` package available that can be installed to get all the required libraries and header files.

On **Windows** the library needs to be seperately compiled to get all the required libraries. Download the [latest stable protobuf release](https://github.com/google/protobuf/releases) (Currently [2.6.1](https://github.com/google/protobuf/releases/tag/v2.6.1)), the windows package will contain the solution files to compile the project in `vsprojects`.

### Preparing the project

Now clone the CppTool project from [the CppTool repository](https://github.com/search-rug/cpptool). If the project was cloned through ssh (the cloning url was `git://something`), then run the command `git submodule update --init` to download the `CppTool-proto` subproject. Otherwise clone the [CppTool-proto](https://github.com/search-rug/cpptool-proto) inside of the CppTool project directory.

The CppTool project also uses CMake, but it will need to be told where LLVM/Clang were installed.
Just like the LLVM/Clang build, please specify the following options to CMake while generating the project:

- `LLVM_DIR` should be set to `<LLVM_INSTALL_DIR>/share/llvm/cmake`
- `CLANG_DIR` should be set to `<LLVM_INSTALL_DIR>/share/clang/cmake`
- On **windows** you will need to set `PROTOBUF_SRC_ROOT_FOLDER` to the `protobuf` folder containing the `vsprojects` directory.

Example cmake command executed in a build directory adjacent to the `CppTool` source directory: 

`cmake -G "Unix Makefiles" -DLLVM_DIR:PATH="/usr/local/share/llvm/cmake" -DCLANG_DIR:PATH="/usr/local/share/clang/cmake" ../CppTool`

If these directories are not set properly then cmake will not be able to generate the building environment for the CppTool.