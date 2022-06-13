**NOTE: This repository cannot be used to build OpenSim 3.x or earlier. For OpenSim 3.x, see [here](https://simtk-confluence.stanford.edu:8443/display/OpenSim/Building+OpenSim+from+Source).**

**NOTE**: You should build all OpenSim dependencies (e.g., SimBody, BTK...) with the same _CONFIGURATION_ (e.g., Release, Debug...) as OpenSim. Failing to do so *may* result in mysterious runtime errors like segfaults.

These instructions require Windows 7, 8 or 10. We support building OpenSim using [Microsoft Visual Studio](https://visualstudio.microsoft.com/).

Table of contents
-----------------
- [Build Instructions on Windows using Visual Studio](#build-instructions-on-windows-using-visual-studio)
  - [Step 1: Get the OpenSim-Core source code](#step-1-get-the-opensim-core-source-code)
  - [Step 2: Get the dependencies](#step-2-get-the-dependencies)
  - [Step 3: Configure and Generate Project Files](#step-3-configure-and-generate-project-files)
  - [Step 4: Build and Install](#step-4-build-and-install)
- [Build Instructions for the Impatient](#build-instructions-for-the-impatient)
- [Complete List of Dependencies](#complete-list-of-dependencies)


# Build Instructions on Windows using Visual Studio

These instructions are recommended if you plan on updating your OpenSim installation, if you want to have control on the dependencies installed, or if you want to contribute back to the project.

## Step 1: Get the OpenSim-Core source code

There are two ways of downloading the OpenSim-Core source code:

* **Method 1**: If you want to get going quickly download and unzip the source code from the [releases](https://github.com/opensim-org/opensim-core/releases) website, for the version of OpenSim you want. We'll assume you unzipped the source code into `C:/opensim-core-source`.

* **Method 2**: If you plan on updating your OpenSim installation or you want to contribute back to the project, clone the opensim-core git repository into `C:/opensim-core-source` using a git version control software. This method will give you a bleeding-edge version of OpenSim-Core.

  * First, download and install a git **version control** software. There are many options:
    * [Git for Windows](https://git-scm.com/download/win), most advanced.
    * [GitHub Desktop](https://desktop.github.com/), easiest.
    * [TortoiseGit](https://tortoisegit.org/download/), good for TortoiseSVN users.

  * If you are using **Git for Windows** open the Windows Explorer, right-click in the window, select _Git Bash Here_ and run the following command:

    ```
    git clone https://github.com/opensim-org/opensim-core.git C:/opensim-core-source
    ```

  * If you are using **Github Desktop** open it, log in using your GitHub account, and click on _File->Clone Repository..._. Select the _URL_ tab at the top and provide the following before clicking _Clone_: 

    * **URL**: `https://github.com/opensim-org/opensim-core.git`

    * **Directory**: `C:/opensim-core-source`

  * If you are using **TortoiseGit** open the Windows Explorer, right-click in the window, select _Git Clone..._, and provide the following before clicking _Ok_:

    * **URL**: `https://github.com/opensim-org/opensim-core.git`

    * **Directory**: `C:/opensim-core-source`



## Step 2: Get the dependencies

In this step, some of the dependencies are obtained manually (you have to download the installers or build them in your own), and some of the dependencies are obtained using superbuild (OpenSim downloads those dependencies for you). If you want a full list of the dependencies please refer to [Complete List of Dependencies](#complete-list-of-dependencies).

1. Download and install [Microsoft Visual Studio](https://visualstudio.microsoft.com/vs/) >= 2019.

    * Visual Studio may not install C++ support by default.

      * During the installation, select the workload **Desktop Development with C++**.

      * If Visual Studio is installed without C++ support, CMake will report the following errors:

        ```
        The C compiler identification is unknown
        The CXX compiler identification is unknown
        ```

2. Download and install [CMake](https://cmake.org/download/) >= 3.2.

3. Use **Superbuild** to download the rest of the dependencies:

    * Open **cmake-gui**.

    * In **Where is the source code** set the directory `C:/opensim-core-source/dependencies`.

    * In **Where to build the binaries** set the directory `C:/opensim-core-dependencies-build`.

    * Click the **Configure** button. A new window should appear asking if you want to create the build directory. Click **yes**.

    * A new window should appear asking for information about the generator:

      * In **Specify the generator for this project** select your version of visual studio (e.g., **Visual Studio 17 2022**, **Visual Studio 16 2019**).

      * In **Optional platform for generator** select to build as 64 bits (e.g., **Win64** or **x64**).

      * If it is not checked by default, check the option **Use default native compilers** and click **Finish**.

    * When the configuration is complete, a list of variables should appear in the main window.

      * To obtain a description of the variable, hover your mouse over the name of the variable.

      * To change the directory where the dependencies are installed, change the value of the variable `CMAKE_INSTALL_PREFIX`. The default value is `C:/opensim-core-dependencies-install`.

      * To select which dependencies you want to download using Superbuild, check the variables named `SUPERBUILD_<dependency-name>`.

      **Note**: Superbuild attempts to determine when dependencies are out of date but is not always successful. It is therefore recommended to build all dependencies from scratch when updating your installation.
  
    * Click **Configure** and **Generate**.

4. Open your console and go to the build directory you specified in step 3 using the command:

    ```
    cd C:/opensim-core-dependencies-build
    ```

5. Use cmake to download, compile and install the dependencies by using the command:

    ```
    cmake --build . --config RelWithDebInfo
    ```

    Alternative values for --config in this command are:
    * **Debug**: debugger symbols, no optimizations (more than 10x slower). Library names end with `_d`.
    * **Release**: no debugger symbols, optimized.
    * **RelWithDebInfo**: debugger symbols, optimized. Bigger but not slower than Release, choose this if unsure.
    * **MinSizeRel**: minimum size, optimized.

    You must run this command for each of the configurations you plan to use with OpenSim (see below). You should run this command for the release configuration last to ensure that you use the release version of the command-line applications instead of the slow debug versions.

6. Optional dependencies:

    * If you want to use **MATLAB scripting**:
      * Download and install [Matlab](https://www.mathworks.com/products/matlab.html) (Requires matlab license)
      * Download and install [Java](https://www.oracle.com/java/technologies/downloads/) >= 1.8

        **Note**: Older versions of MATLAB may use an older version of JVM. Run `ver` in MATLAB to check MATLAB's JVM version (must be >= 1.8).

        **Note**: Java development kit >= 1.9 requires CMake >= 3.10.

      * Download and unzip [SWIG](https://www.swig.org/download.html) (4.0.2)

        **Note**: In the link, there is a version for windows with pre-built binaries called _swigwin_.

    * If you want to use **Python scripting**:   

      * Donwload and install **Python** with **numpy**. There are two ways to achieve this:

        * **Method 1**: Download and install [Anaconda](https://www.anaconda.com/products/distribution).

          * Numpy should come with anaconda. However, if it is not included, you can install numpy with the command `conda install numpy`

        * **Method 2**: Download and install [Python](https://www.python.org/downloads/windows/) (Python 2 >= 2.7 or Python 3 >= 3.5)

          * You can install numpy in python with the command `py -m pip install numpy`

      * Download and unzip [SWIG](https://www.swig.org/download.html) (4.0.2)

        **Note**: In the link, there is a version for windows with pre-built binaries called _swigwin_.

## Step 3: Configure and Generate Project Files

1. Open **cmake-gui**.

2. In **Where is the source code** set the directory `C:/opensim-core-source`.

3. In **Where to build the binaries** set the directory `C:/opensim-core-build`.

4. Click the **Configure** button. A new window should appear asking if you want to create the build directory. Click **yes**.

    * A new window should appear asking for information about the generator:

      * In **Specify the generator for this project** select your version of visual studio (e.g., **Visual Studio 17 2022**, **Visual Studio 16 2019**).

      * In **Optional platform for generator** select to build as 64 bits (e.g., **Win64** or **x64**).

      * If it is not checked by default, check the option **Use default native compilers** and click **Finish**.

    * When the configuration is complete, a list of variables should appear in the main window.

      * To obtain a description of the variable, hover your mouse over the name of the variable. Here, we explain the most common variables.

      * Checking some of the variables (e.g., `BUILD_PYTHON_WRAPPING`, `BUILD_JAVA_WRAPPING`...) may require the installation of optional libraries. Please, refer to the terminal at the bottom of CMake GUI to check which libraries are missing. In [Complete List of Dependencies](#complete-list-of-dependencies) you will find instructions on how to obtain those libraries.

      * Where do you want to install OpenSim-Core on your computer? Set this by changing the `CMAKE_INSTALL_PREFIX` variable. We'll assume you set it to `C:/opensim-core`. If you choose a different installation location, make sure to use **yours** where we use `C:/opensim-core` below.

      * Set the remaining configuration options as desired.
        * `BUILD_API_EXAMPLES` to compile C++ API examples.
        * `BUILD_TESTING` to ensure that OpenSim works correctly. The tests take a while to build; if you want to build OpenSim quickly, you can turn this off.
        * `BUILD_JAVA_WRAPPING` if you want to access OpenSim through MATLAB or Java, this require the installation of optional dependencies (see [Step 2: Get the dependencies](#step-2-get-the-dependencies)).
        * `BUILD_PYTHON_WRAPPING` if you want to access OpenSim through Python, this require the installation of optional dependencies (see [Step 2: Get the dependencies](#step-2-get-the-dependencies)). CMake sets PYTHON_* variables to tell you the Python version used when building the wrappers.
        * `OPENSIM_PYTHON_VERSION` to choose if the Python wrapping is built for Python 2 or Python 3.
        * `BUILD_API_ONLY` if you don't want to build the command-line applications.
        * `OPENSIM_WITH_CASADI` if you want support for _MocoCasADiSolver_.
        * `OPENSIM_WITH_TROPTER` if you want support for _MocoTropterSolver_.

      * Click the **Configure** button again. Then, click **Generate** to make Visual Studio project files in the build directory.


## Step 4: Build and Install

1. Open `C:/opensim-core-build/OpenSim.sln` in Visual Studio.

2. Select your desired Solution configuration from the drop-down at the top.

    * **Debug**: debugger symbols, no optimizations (more than 10x slower). Library names end with `_d`.
    * **Release**: no debugger symbols, optimized.
    * **RelWithDebInfo**: debugger symbols, optimized. Bigger but not slower than Release, choose this if unsure.
    * **MinSizeRel**: minimum size, optimized.
  
    You at least want release libraries (the last 3 count as release), but you can have debug libraries coexist with them. To do this, go through the installation process twice, once for each of the two configurations. You should install the release configuration last to ensure that you use the release version of the command-line applications instead of the slow debug versions.

3. Build the API documentation. This is optional, and you can only do this if you have _Doxygen_ (see [Complete List of Dependencies](#complete-list-of-dependencies)). Build the documentation by right-clicking **doxygen** and selecting **Build**.

4. Build the libraries, etc. by right-clicking **CmakePredefinedTargets->ALL_BUILD** and selecting **Build**.

5. Run the tests by right-clicking **CmakePredefinedTargets->RUN_TESTS** or **RUN_TESTS_PARALLEL** and selecting **Build**.

6. Install OpenSim-Core by right-clicking **CmakePredefinedTargets->INSTALL** and selecting **Build**.

### Set Environment Variables

  In order to use the OpenSim-Core command-line applications or use OpenSim-Core libraries in your own application, you must add the OpenSim-Core `bin/` directory to your `PATH` environment variable.

  * In the **Windows toolbar** (Windows 10), **Start screen** (Windows 8) or **Start menu** (Windows 7), search `environment`.

  * Select **Edit the system environment variables**.

  * Click **Environment Variables...**.

  * Under **System variables**, click **Path**, then click **Edit**.

  * Add `C:/opensim-core/bin;` to the front of of the text field. Don't forget the semicolon!

# Build Instructions for the Impatient

These instructions are recommended if you are in a rush and you want a quicker way of building and installing OpenSim-Core.

* Get [Microsoft Visual Studio Community](https://visualstudio.microsoft.com/vs/) (>= 2019).
  * During the installation, select the workload Desktop Development with C++.
* Get [Git for Windows](http://git-scm.com/download/win).
  * Choose *Use Git from the Windows Command Prompt*.
* Get [CMake](https://cmake.org/download/) (>= 3.2).
  * Choose *Add CMake to the system PATH for all users*.
* Get [Chocolatey](https://chocolatey.org/install).
* In _PowerShell_, _run as Administrator_:

  ```powershell
  choco install python3 jdk8 swig
  py -m pip install numpy
  ```

* In _PowerShell_:

  ```powershell
  cd C:/
  git clone https://github.com/opensim-org/opensim-core.git
  mkdir opensim_dependencies_build
  cd .\opensim_dependencies_build
  cmake ..\opensim-core\dependencies                                 `
        -G"Visual Studio 17 2022"                                    `
        -DCMAKE_INSTALL_PREFIX="..\opensim_dependencies_install"
  cmake --build . --config RelWithDebInfo -- /maxcpucount:8
  cd ..
  mkdir opensim_build
  cd .\opensim_build
  cmake ..\opensim-core                                              `
        -G"Visual Studio 17 2022"                                    `
        -DCMAKE_INSTALL_PREFIX="..\opensim_install"                  `
        -DOPENSIM_DEPENDENCIES_DIR="..\opensim_dependencies_install" `
        -DBUILD_JAVA_WRAPPING=ON                                     `
        -DBUILD_PYTHON_WRAPPING=ON                                   `
        -DWITH_BTK=ON                                                `
	-DOPENSIM_WITH_CASADI=OFF                                    `
	-DOPENSIM_WITH_TROPTER=OFF
  cmake --build . --config RelWithDebInfo -- /maxcpucount:8
  ctest --build-config RelWithDebInfo --parallel 8
  cmake --build . --config RelWithDebInfo --target install -- /maxcpucount:8
  ```

**Note**: Please add `<FULL-DIR>\opensim_install\bin` to your PATH variable as per [Set Environment Variales](#set-environment-variables).  
Example: If `opensim_install` is in `C:`, add `C:\opensim_install\bin;` to your PATH. 

# Complete list of dependencies

* **operating system**: Windows 7, 8, or 10.
* **cross-platform build system**: [CMake](https://cmake.org/download/) >= 3.2
* **compiler / IDE**: [Microsoft Visual Studio](https://visualstudio.microsoft.com/vs/) >= 2019.
    * The *Community* variant is sufficient and is free for everyone.
    * Visual Studio 2019 may not install C++ support by default.
      * During the installation, select the workload
        *Desktop Development with C++*.
      * If Visual Studio is installed without C++ support, CMake will report
        the following errors:
        ```
        The C compiler identification is unknown
        The CXX compiler identification is unknown
        ```    

* **physics engine**: 
    * Let OpenSim get this for you using superbuild (see [Step 2: Get the dependencies](#step-2-get-the-dependencies)), or
    * [Build on your own from latest master branch](
      https://github.com/simbody/simbody).

* **C3D file support**: Biomechanical-ToolKit Core or EZC3D, we use the latter by default. 
    * Let OpenSim get this for you using superbuild (see [Step 2: Get the dependencies](#step-2-get-the-dependencies)).

* **command-line argument parsing**: docopt.cpp. Two options:
    * Let OpenSim get this for you using superbuild (see [Step 2: Get the dependencies](#step-2-get-the-dependencies)), much easier!
    * [Build on your own](https://github.com/docopt/docopt.cpp) (no instructions).

* **logging**: spdlog. Two options:
    * Let OpenSim get this for you using superbuild (see [Step 2: Get the dependencies](#step-2-get-the-dependencies)), much easier!
    * [Build on your own](https://github.com/gabime/spdlog).

* **Moco optimal control solvers**: Solving optimal control problems with 
    OpenSim's Moco module requires either CasADi or Tropter. Use superbuild for
    all these dependencies (except for Tropter, which is part of this
    repository).
    * **MocoCasADiSolver** (optional): [CasADi](https://web.casadi.org/get/) (LGPL).
    * **MocoTropterSolver** (optional): Tropter.
        * **matrix library**: [Eigen](http://eigen.tuxfamily.org) >= 3.3.7
        * **sparse matrix algorithms**: [ColPack](https://github.com/CSCsw/ColPack).
        * **automatic differentiation**: [ADOL-C](https://github.com/coin-or/ADOL-C) >= 2.6.3.
    * **nonlinear optimizer** (required if building with CasADi or Tropter): 
        [IPOPT](https://github.com/coin-or/Ipopt) >= 3.12.8.

* **API documentation** (optional):
  [Doxygen](https://www.doxygen.nl/download.html) >= 1.8.6

* **version control** (optional): git. There are many options:
    * [Git for Windows](https://git-scm.com/download/win), most advanced.
    * [GitHub Desktop](https://desktop.github.com/), easiest.
    * [TortoiseGit](https://tortoisegit.org/download/), good for TortoiseSVN users.

* **Bindings** (optional): [SWIG](https://www.swig.org/download.html) 4.0.2.
    * **Note**: In the link, there is a version for windows with pre-built binaries called _swigwin_.
    * **MATLAB scripting** (optional): [Java Development Kit (JDK)](https://www.oracle.com/java/technologies/downloads/) >= 1.8, [Matlab](https://www.mathworks.com/products/matlab.html) (Requires Matlab License).
        * Note: Older versions of MATLAB may use an older version of JVM. Run
                'ver' in MATLAB to check MATLAB's JVM version (must be >= 1.8).
        * Note: JDK >= 1.9 requires CMake >= 3.10.
    * **Python scripting** (optional): Python 2 >= 2.7 or Python 3 >= 3.5, with NumPy. There are two ways to achieve this:
      * **Method 1**: Download and install [Anaconda](https://www.anaconda.com/products/distribution).
        * Numpy should come with anaconda. However, if it is not included, you can install numpy with the command: `conda install numpy`
      * **Method 2**: Download and install [Python](https://www.python.org/downloads/windows/) (Python 2 >= 2.7 or Python 3 >= 3.5).
        * You can install numpy in python with the command: `py -m pip install numpy`
    * The choice between 32-bit/64-bit must be the same between Java, Python,
      and OpenSim, we only build/test/support 64-bit platforms.
