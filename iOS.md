The iOS version utilises the native WKWebView.

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

#### Prerequisites

You will need

- [.Net Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- [AIR-Tools](https://github.com/tuarua/AIR-Tools/)
- Xcode 11.6
- AIR 33.1.1.217+

#### The ANE + Dependencies
Change directory into the _example-mobile_ folder eg

```bash
cd /MyMac/dev/AIR/WebViewANE/example-mobile
```

Run the _"air-tools"_ command (You will need [AIR-Tools](https://github.com/tuarua/AIR-Tools/) installed)

```bash
air-tools install
```

**NEW** This tool now: 

1. Downloads the WebViewANE and dependencies.
1. Applies all required Android Manifest, InfoAdditons and Entitlements to your app.xml. See air package.json

***

The iOS WebViewANE is written in Swift. We need to package the Swift libraries (along with a couple of dynamic frameworks) with our AIR app

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/frameworks-package.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/frameworks-package.png)

After the ipa is created unzip it and confirm there is a "Frameworks" folder in the root of the .app package.