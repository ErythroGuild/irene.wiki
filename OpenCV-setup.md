# OpenCV setup
These are the steps I followed at the time when initially setting up OpenCV, both for development, and for release. These instructions may be out of date, but they represent a possible starting point for any new setups.

## Development
This consists of setting up OpenCVSharp's debugger watch window. A custom visualizer is needed because the C++ version ([Image Watch](https://marketplace.visualstudio.com/items?itemName=VisualCPPTeam.ImageWatchForVisualStudio2022)) does not work for the C# (OpenCVSharp) wrapper. Info for these steps comes from [咸愚翻生](https://blog.csdn.net/weixin_42770591/article/details/122068806), [MSDN](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-install-a-visualizer?view=vs-2022), [this OpenCVSharp issue](https://github.com/shimat/opencvsharp/issues/1155), and trial and error.

* The original instructions can be found on [the OpenCVSharp wiki](https://github.com/shimat/opencvsharp/wiki/Debugger-Visualizer), but [the provided .dll](https://github.com/shimat/opencvsharp/blob/master/src/OpenCvSharp.DebuggerVisualizers/OpenCvSharp.dll) does not appear to work on Visual Studio 2017/2019/2022+.

* Download the source code from [the OpenCVSharp repo](https://github.com/shimat/opencvsharp) (use the tag/release closest to the Nuget version used, I used [@4.5.3.20211228](https://github.com/shimat/opencvsharp/tree/4.5.3.20211228) for Nuget version `4.5.5.20211231`).

* Open the .sln, find the DebuggerVisualizers .csproj (`/src/OpenCvSharp.DebuggerVisualizers`). Right-click and add a new dependency, the Microsoft debugger visualizers .dll corresponding to the Visual Studio version you're using. In my case (Visual Studio 2022), it was at: `C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Packages\Debugger\Visualizers\netstandard2.0`. (I may have used a different version, e.g. `netcoreapp` instead of `netstandard2.0`, but I'm pretty sure this is what I used.)

* Build the `OpenCVSharp.DebuggerVisualizers` project. The built output should be found at `src/OpenCvSharp.DebuggerVisualizers/bin/Debug/OpenCvSharp.DebuggerVisualizers.dll`.

* Copy the `.dll` file to `%USERPROFILE%/Documents/Visual Studio 2022/Visualizers`, and then make another copy and put it in `%USERPROFILE%/Documents/Visual Studio 2022/Visualizers/netstandard2.0`. Restart Visual Studio and the visualizer should now work when you go to debug.

## Ubuntu 22.04, OpenCV 4.5.3

***Note:** I installed .NET on my VPS via Microsoft's "`install.sh`" script instead of via package manager, because I set everything up in May before Ubuntu 22.04 was officially supported. This *shouldn't* affect anything, but I'm noting it here just in case.*

The only OpenCVSharp runtime for Ubuntu that's already provided on Nuget is for Ubuntu 18.04, and it does not work for Ubuntu 22.04 (which is what my VPS runs). (It seems like it does not work for Ubuntu 20.04 either.) Instead, OpenCVSharp (and also OpenCV) need to be compiled on the target platform in order to get a valid `libOpenCvSharpExtern.so` file. The following steps have been synthesized from [the OpenCV docs](https://docs.opencv.org/4.5.5/d7/d9f/tutorial_linux_install.html#tutorial_linux_install_quick_build_contrib) and [the OpenCVSharp readme](https://github.com/shimat/opencvsharp#ubuntu-1804-1). (For reference, the OpenCV docs mentioned above are found in OpenCV tutorials -> Introduction to OpenCV -> Installation in Linux.)

* Follow the instructions in [the OpenCV docs](https://docs.opencv.org/4.5.5/d7/d9f/tutorial_linux_install.html#tutorial_linux_install_quick_build_contrib), under Quick Start -> Build with opencv_contrib. Apart from the explicitly listed dependencies (wget, g++, unzip, and cmake), I did not have to install any other dependencies.

* Next, follow the instructions in [the OpenCVSharp readme](https://github.com/shimat/opencvsharp#ubuntu-1804-1), checking out OpenCVSharp with the tag closest to the Nuget OpenCVSharp package that was used.

* The version of OpenCVSharp used ([@4.5.3.20211228](https://github.com/shimat/opencvsharp/tree/4.5.3.20211228)) has a compilation error when compiled against the latest version of OpenCV. There is an open pull request for this issue [here](https://github.com/shimat/opencvsharp/pull/1419). Until it is fixed, before compiling OpenCVSharp, first apply the changes in that pull request to the source files: on L191 of `src/OpenCvSharpExtern/aruco.h`, change `cv::aruco::drawAxis(*image, *cameraMatrix, *distCoeffs, *rvec, *tvec, length)` to `cv::drawFrameAxes(*image, *cameraMatrix, *distCoeffs, *rvec, *tvec, length, 3)`.

* The VPS I compiled OpenCVSharpExtern on only had 1GB of RAM, and would crash a few minutes into compilation. Adding ~8GB of swap (+ the existing 512MB) was enough to allow the compilation to finish. This compilation process took over an hour.

* Instead of setting an environment variable with `export LD_LIBRARY_PATH=`, persisting the settings across reset should be done by adding a `.conf` file (e.g. `opencv.conf`) to the directory `/etc/ld.so.conf.d`, and then running `sudo ldconfig`. The `.conf` file only needs to contain the directly to the build output of `libOpenCvSharpExtern.so`, which in my case was `/home/ernest/opencv/opencvsharp/src/build/OpenCvSharpExtern`.

## Ubuntu 22.04, OpenCV 4.6.0

***Note:** For this build, the final result was not tested(!) so there may still be issues. The result was put on a VPS with .NET 7 installed via snap, undoing the old, manual installation (that was sorta sketchy in the first place).*

In contrast with the previous attempt, this time I spun up a new Linode VM just for the build (sidestepping the need for adjusting swap size)--4 GB RAM, 2 CPU cores, and 80 GB storage (last part doesn't really matter). The build output was then copied to my machine via SCP, and then copied to the target VPS. (The build VM was then deleted.)

* I basically followed the dockerfile provided in the OpenCvSharp repo: https://github.com/shimat/opencvsharp/blob/master/docker/ubuntu20-dotnet6sdk-opencv4.6.0/Dockerfile

* One thing to be aware of is that copy-pasting the commands directly will end up putting things in the home directory (`~/`), and the dockerfile expects things to be in the root directory--this means some lines will have to be adjusted: `cmake -D OPENCV_EXTRA_MODULES_PATH=/opencv_contrib/modules` needed to be changed to `cmake -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules`, and (I think?) similar adjustments needed to be made to the OpenCvSharp make command.

* Some development libraries were missing from Ubuntu 22.04, but due to the way I built OpenCV last time, they couldn't have been working then either--I probably just haven't run into where this breaks yet.
    * `libtheora-dev` wasn't working for me on the VirtualBox Ubuntu 22.04 VM I set up, but it worked fine on the Linode VPS.
    * `libavresample` has been superseded by `libswresample`, but it doesn't seem OpenCV is set up to use it, so even if it exists it won't be used during compilation (and some functionality seems to be disabled?)
    * `libdc1394-22-dev` has been replaced by `libdc1394-dev`--this seemed to work just fine, but again, I have no idea if something subtle actually broke.