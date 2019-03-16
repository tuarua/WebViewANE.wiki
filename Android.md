The Android version utilises the native WebView. 

#### Prerequisites

You will need

- PowerShell on Windows
- [wget](http://rudix.org/packages/wget.html) on Mac
- AIR 32

#### The ANE + Dependencies
From the Terminal cd into /example-mobile and run:
````shell
bash get_android_dependencies.sh
`````

#### App.xml

````xml
<extensions>
    <extensionID>com.tuarua.WebViewANE</extensionID>
    <extensionID>com.tuarua.frekotlin</extensionID>
    <extensionID>com.google.code.gson.gson</extensionID>
    ...
</extensions>
`````