This page describes how to build OpenCppCoverage from sources.

# Requirements
 - Visual Studio 2017 version 15.5.X ``Desktop development with C++``
 - Visual Studio 2017 modules ``MFC and ATL support (x86 and x64)`` and ``Visual C++ ATL support``
 - Python 2.7 (https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi)
 - Git (``git.exe`` must be in your ``PATH``)

# Get sources
Simply run the command: ``git checkout https://github.com/OpenCppCoverage/OpenCppCoverage.git``.

# Build third party libraries 
To build third party libraries, OpenCppCoverage uses [Vcpkg](https://github.com/Microsoft/vcpkg).

Run ``BuildThirdPartyDependencies.bat`` located in the root folder to build the third party libraries.
**Warning: It will take several hours**.

``BuildThirdPartyDependencies.bat`` does the following things:
 - Checkout the sources of Vcpkg
 - Build vcpkg.exe
 - Compile all libraries
 - Create the nuget package ``ThirdParty``
 - Install the nuget package ``ThirdParty``

# Compilation
Open ``CppCoverage.sln`` and build the project ``OpenCppCoverage``.

Remarks:
- You need Visual Studio 2017 module ``C++/CLI support`` to load the project ``TestCppCli`` and to run the test ``CppCliTest.ManagedUnManagedModule``
- You need Visual Studio 2013 to run the test ``CodeCoverageRunnerTest.OptimizedBuild``

# Run OpenCppCoverage
``msdia140.dll`` must be available in the ``$(TargetDir)`` of the project: 
 - Copy ``VISUAL_STUDIO_ROOT\DIA SDK\bin\amd64\msdia140.dll`` to the folders ``x64\Debug`` and ``x64\Release`` 
 - Copy ``VISUAL_STUDIO_ROOT\DIA SDK\bin\msdia140.dll`` to the folders ``Debug`` and ``Release``. 

To run OpenCppCoverage, right click on the project ``OpenCppCoverage``, select ``Set as StartUp Project`` and run the project.
