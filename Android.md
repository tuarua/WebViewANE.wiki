The Android version utilises the native WebView. 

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
