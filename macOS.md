### Prerequisites

You will need

- AIR 32+
- [.Net Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- [AIR-Tools](https://github.com/tuarua/AIR-Tools/)

#### The ANE + Dependencies
Change directory into the _example-desktop-complete_ folder eg

```bash
cd /MyMac/dev/AIR/WebViewANE/example-desktop-complete
```

Run the _"air-tools"_ command (You will need [AIR-Tools](https://github.com/tuarua/AIR-Tools/) installed)

```bash
air-tools install
```

**NEW** This tool now: 

1. Downloads the WebViewANE and dependencies.
1. Applies all required Android Manifest, InfoAdditons and Entitlements to your app.xml. See air package.json

FreSwift.ane contains required Swift libraries.
Although it contains no callable functions we must declare it before all other ANEs.

```actionscript
private var freSwiftANE:FreSwift = new FreSwift();
```
