The Windows version utilises the [CefSharp WinForms](https://github.com/cefsharp/CefSharp) version of Chromium Embedded Framework.

### Prerequisites

You will need

- PowerShell on Windows
- AIR 30 or higher

#### The ANE + Dependencies
From the command line cd into /example-desktop-complete and run in PowerShell:
```shell
get_dependencies.ps1
```

#### C# library files Important!
* C# and CefSharp binaries are now packaged inside the ANE. All previous versions of these **need to be deleted** from your AIRSDK if you upgrade to 2.5.0+.     

* [FreSharp.ane](https://github.com/tuarua/FreSharp/releases) is now a required dependency for Windows. 

* This ANE and CEF were built with MS Visual Studio 2015. As such your machine (and user's machines) will need to have Microsoft Visual C++ 2015 Redistributable (x86) runtime installed.
https://www.microsoft.com/en-us/download/details.aspx?id=48145

* This ANE also uses .NET 4.6.2 Framework. As such your machine (and user's machines) will need to have to have this (or greater) installed.
https://support.microsoft.com/en-us/help/3151802/the-net-framework-4-6-2-web-installer-for-windows

#### Packaging for release
It is highly recommended you package your app for release using an installer.   

Please see the [win_installer](https://github.com/tuarua/WebViewANE/blob/master/win_installer/README.md) folder for an example [Inno Setup](http://www.jrsoftware.org/isinfo.php) project which handles .NET 4.6.2 and MSV2015 dependencies.