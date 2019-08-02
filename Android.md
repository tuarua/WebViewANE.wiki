The Android version utilises the native WebView. 

#### Prerequisites

You will need

- PowerShell on Windows
- [wget](http://rudix.org/packages/wget.html) on Mac
- AIR 32 or greater

#### The ANE + Dependencies
From the Terminal cd into /example-mobile and run:
```shell
bash get_android_dependencies.sh
```

#### App.xml

```xml
<extensions>
    <extensionID>com.tuarua.WebViewANE</extensionID>
    <extensionID>com.tuarua.frekotlin</extensionID>
    <extensionID>com.google.code.gson.gson</extensionID>
    ...
</extensions>
```

#### AIR 32 & 33
This ANE is built against AIR 33 SDK. If you wish to use with AIR 32 you will need to replace dx.jar in lib/android/bin/ with [this one](https://github.com/tuarua/Android-ANE-Dependencies/blob/master/AIR32_patch/lib/android/bin/dx.jar?raw=true)