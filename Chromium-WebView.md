The Windows version utilises the [CefSharp WinForms](https://github.com/cefsharp/CefSharp) version of Chromium Embedded Framework.

### Prerequisites

You will need

- AIR 30+
- [.Net Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- [AIR-Tools](https://github.com/tuarua/AIR-Tools/)

#### The ANE + Dependencies
Change directory into the _example-desktop-complete_ folder eg

```bash
cd C:\MyWindows\dev\AIR\WebViewANE\example-desktop-complete
```

Run the _"air-tools"_ command (You will need [AIR-Tools](https://github.com/tuarua/AIR-Tools/) installed)

```bash
air-tools install
```

**NEW** This tool now: 

1. Downloads the WebViewANE and dependencies.
1. Applies all required Android Manifest, InfoAdditons and Entitlements to your app.xml. See air package.json

#### C# library files Important!
* C# and CefSharp binaries are now packaged inside the ANE. All previous versions of these **need to be deleted** from your AIRSDK if you upgrade to 2.5.0+.     

* [FreSharp.ane](https://github.com/tuarua/FreSharp/releases) is now a required dependency for Windows. 

* This ANE and CEF were built with MS Visual Studio 2015. As such your machine (and user's machines) will need to have Microsoft Visual C++ 2019 or higher Redistributable (x86) runtime installed.
https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0

* This ANE also uses .NET 4.6.2 Framework. As such your machine (and user's machines) will need to have to have this (or greater) installed.
https://support.microsoft.com/en-us/help/3151802/the-net-framework-4-6-2-web-installer-for-windows

#### Packaging for release
It is highly recommended you package your app for release using an installer.   

Please see the [win_installer](https://github.com/tuarua/WebViewANE/blob/master/win_installer/README.md) folder for an example [Inno Setup](http://www.jrsoftware.org/isinfo.php) project which handles .NET 4.6.2 and MSV2019 dependencies.