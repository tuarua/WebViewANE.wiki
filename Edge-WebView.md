> Available from Version 1.7.0 

The Windows Edge WebView utilises the [Modern WebView WPF](https://docs.microsoft.com/en-us/windows/communitytoolkit/controls/wpf-winforms/webview) version.
Please see [Microsoft's known issues](https://docs.microsoft.com/en-us/windows/communitytoolkit/controls/wpf-winforms/webview-known-issues) before opening an issue on the WebViewANE repo.

The main benefits are:
- support for AAC and H.264 codec
- smaller dependency footprint (single dll of ~150KB)

### WebView2

Microsoft are in the process of replacing WebView with the Chromium based [WebView2](https://docs.microsoft.com/en-us/microsoft-edge/webview2/) (currently in preview).

WebView2 will **not**, repeat **not**, use the user's Edge Chromium browser. 

It will come in 2 flavours:
* Evergreen - Will use new [WebView2 Runtime & Installer](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution#microsoft-edge-webview2-runtime) (due Q4 2020). It will be **your** responsibility to ensure your installer checks for and installs this separate runtime.
* Fixed - This will require packaging the CEF binaries with your app, in the same way CefSharp does.

More details are available on the [Microsoft website](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution#microsoft-edge-webview2-runtime).

### Prerequisites

You will need

- [Windows 10 April 2018 Update](https://aka.ms/edge17)
- PowerShell on Windows
- AIR 32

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

* If you only wish to use the Edge WebView and not the CefSharp Chromium version then you can download and use **WebViewANE.Edge.ane**
from [https://github.com/tuarua/WebViewANE/releases](https://github.com/tuarua/WebViewANE/releases)

#### Packaging for release
It is highly recommended you package your app for release using an installer.   

Please see the [win_installer](https://github.com/tuarua/WebViewANE/blob/master/win_installer/README.md) folder for an example [Inno Setup](http://www.jrsoftware.org/isinfo.php) project which handles .NET 4.6.2 and MSV2015 dependencies.