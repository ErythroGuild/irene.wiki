# OpenCV setup
These are the steps I followed at the time when initially setting up OpenCV, both for development, and for release. These instructions may be out of date, but they represent a possible starting point for any new setups.

## Development
This consists of setting up OpenCVSharp's debugger watch window. A custom visualizer is needed because the C++ version ([Image Watch](https://marketplace.visualstudio.com/items?itemName=VisualCPPTeam.ImageWatchForVisualStudio2022)) does not work for the C# (OpenCVSharp) wrapper. Info for these steps comes from [咸愚翻生](https://blog.csdn.net/weixin_42770591/article/details/122068806), [MSDN](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-install-a-visualizer?view=vs-2022), [this OpenCVSharp issue](https://github.com/shimat/opencvsharp/issues/1155), and trial and error.

* The original instructions can be found on [the OpenCVSharp wiki](https://github.com/shimat/opencvsharp/wiki/Debugger-Visualizer), but [the provided .dll](https://github.com/shimat/opencvsharp/blob/master/src/OpenCvSharp.DebuggerVisualizers/OpenCvSharp.dll) does not appear to work on Visual Studio 2017/2019/2022+.

* Download the source code from [the OpenCVSharp repo](https://github.com/shimat/opencvsharp) (use the tag/release closest to the Nuget version used, I used [@4.5.3.20211228](https://github.com/shimat/opencvsharp/tree/4.5.3.20211228) for Nuget version `4.5.5.20211231`).

* Open the .sln, find the DebuggerVisualizers .csproj (`/src/OpenCvSharp.DebuggerVisualizers`). Right-click and add a new dependency, the Microsoft debugger visualizers .dll corresponding to the Visual Studio version you're using. In my case (Visual Studio 2022), it was at: `C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Packages\Debugger\Visualizers\netstandard2.0`. (I may have used a different version, e.g. `netcoreapp` instead of `netstandard2.0`, but I'm pretty sure this is what I used.)

* Build the `OpenCVSharp.DebuggerVisualizers` project. The built output should be found at `src/OpenCvSharp.DebuggerVisualizers/bin/Debug/OpenCvSharp.DebuggerVisualizers.dll`.

* Copy the `.dll` file to `%USERPROFILE%/Documents/Visual Studio 2022/Visualizers`, and then make another copy and put it in `%USERPROFILE%/Documents/Visual Studio 2022/Visualizers/netstandard2.0`. Restart Visual Studio and the visualizer should now work when you go to debug.

## Ubuntu 22.04

***Note:** I installed .NET on my VPS via Microsoft's "`install.sh`" script instead of via package manager, because I set everything up in May before Ubuntu 22.04 was officially supported. This *shouldn't* affect anything, but I'm noting it here just in case.*