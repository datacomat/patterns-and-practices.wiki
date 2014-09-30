### “Installing” FastMM

Download the latest release of FastMM from the [sourceforge repository](http://sourceforge.net/projects/fastmm/).

Extract the downloaded zip to a suitable location and add the resulting folder containing the source files (_FastMM4.pas_ etc) to your Delphi IDE _Library Path_ (in _Environment Options_)


### Using the FastMM Memory Manager

To incorporate FastMM4 in a Delphi application simply add **FastMM4** as the first unit in the uses list of the project source (dpr).

By default when running under the IDE FastMM will always report memory leaks upon termination of a running app (under the debugger).



### Compiler Settings for Field Diagnostics

To have memory leaks and other memory related errors reported to a file (e.g. for capturing leak reports in the field), the application must be compiled with settings specifically to enable this:

1. Add a “Conditional Define” to the project options:  FullDebugMode

2. To improve the quality of the leak report, ensure the following:

     Compiler Options          | Setting
     :-------------------------|:-------:
     Stack frames              |    ON
     Optimization              |    OFF
     Debug Info                |    ON
     Compile with debug DCU’s  |    ON

     Linker Options            | Setting
     :-------------------------|:-------:
     Include TD32 info         |    ON


### Support DLL Required

When running the application compiled with **FullDebugMode** enabled, a support DLL **must** be available to the application at runtime.  The simplest way to achieve this is to ensure that a copy of the required DLL is present in the same folder as the application EXE.

The DLL is called **FastMM_FullDebugMode.dll** and is to be found in a sub-folder of the FastMM source:

    C:\dev\vendor\fastmm\FullDebugMode DLL\Precompiled

In the above path, **c:\dev\vendor\fastmm** is the “root” folder of FastMM library source folder.

This DLL is also required to be on the path when running such an EXE under the debugger, so it is a good idea to always add the **FastMM_FullDebugMode.DLL** to the BIN folder of your Delphi IDE(s).

In the Delphi IDE bin folder you will also find a file called **BorlndMM.DLL**.  This is the memory manager used by the Delphi IDE itself.  FastMM comes with a replacement version of this DLL also, which can provide performance improvements to the IDE, if you wish (_this is entirely optional_).



### Create and Write Permissions in Application Runtime Folder

Note that an application EXE compiled with **FullDebugMode** requires that the user has create and write permissions in the folder containing the EXE file since this is where FastMM will attempt to create the memory leak/error report.


### Building for Release

When building an application for release, the **FullDebugMode** conditional define should be removed and compiler settings configured for optimal performance.  As always when changing compiler settings, a FULL BUILD is then required rather than a simple compile, otherwise the Delphi compiler may not recompile any units since the unit source itself has not been modified.

When **FullDebugMode** is NOT defined, no additional DLL is required by the application.



