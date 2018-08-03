> Available from Version 1.7.0 

The Windows Edge WebView utilises the [Modern WebView WPF](https://blogs.windows.com/msedgedev/2018/05/09/modern-webview-winforms-wpf-apps/#mh4ekgmTgRO7lpe2.97) version.

It is still quite raw and doesn't have the feature set of CEF. Please consider it a beta feature.

Please see [Microsoft's known issues](https://github.com/Microsoft/WindowsCommunityToolkit/blob/master/docs/controls/WebView-known-issues.md) before opening an issue on the WebViewANE repo.

The main benefits are:
* support for AAC and H.264 codec
* smaller dependency footprint (single dll of ~150KB)

### Prerequisites

You will need

- [Windows 10 April 2018 Update](https://aka.ms/edge17)
- PowerShell on Windows
- AIR 30

#### The ANE + Dependencies
From the command line cd into /example-desktop-complete and run in PowerShell:
````shell
PS get_dependencies.ps1
`````

#### C# library files Important!
* Copy the contents of the **c_sharp_libs_x86** folder into the bin folder of your AIRSDK. 

The location of this will vary depending on your IDE. These dlls and other cef files need to reside in the folder where adl.exe is run from.

* This ANE was built with MS Visual Studio 2015. As such your machine (and user's machines) will need to have Microsoft Visual C++ 2015 Redistributable (x86) runtime installed.
https://www.microsoft.com/en-us/download/details.aspx?id=48145

* This ANE also uses .NET 4.6.2 Framework. As such your machine (and user's machines) will need to have to have this (or greater) installed.
https://support.microsoft.com/en-us/help/3151802/the-net-framework-4-6-2-web-installer-for-windows

When done your AIRSDK bin folder should look similar to this:

![https://raw.githubusercontent.com/wiki/tuarua/WebViewANE/images/bin-folder.png](https://raw.githubusercontent.com/wiki/tuarua/WebViewANE/images/bin-folder.png)

#### Windows 64bit

AIR29 now includes 32bit and 64bit in the AIR SDK.
However it appears adl.exe is 32bit only. Therefore when debugging use x86 version of the cef and cefsharp dlls.

If you are using the 64bit version for release follow the above instructions replacing x86 with x64 where applicable

#### Packaging for release
It is highly recommended you package your app for release using an installer.  

For release builds, the c_sharp_libs_x86 files need to be packaged in the same folder as your exe.  

Please see the [win_installer](https://github.com/tuarua/WebViewANE/blob/master/win_installer/README.md) folder for an example [Inno Setup](http://www.jrsoftware.org/isinfo.php) project which handles .NET 4.6.2 and MSV2015 dependencies.