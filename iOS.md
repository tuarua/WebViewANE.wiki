The iOS version utilises the native WKWebView.

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

#### Prerequisites

You will need

- [wget](http://rudix.org/packages/wget.html)
- Xcode 10.1
- AIR 32

#### The ANE + Dependencies
From the Terminal cd into /example-mobile and run:
````shell
bash get_ios_dependencies.sh
`````

#### App.xml

````xml
<extensions>
    <extensionID>com.tuarua.WebViewANE</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest.

````xml
<InfoAdditions>
    <![CDATA[
        <key>MinimumOSVersion</key>
        <string>9.0</string>
        ...
    ]]>
</InfoAdditions>
`````

The iOS WebViewANE is written in Swift. We need to package the Swift libraries (along with a couple of dynamic frameworks) with our AIR app

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/frameworks-package.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/frameworks-package.png)

After the ipa is created unzip it and confirm there is a "Frameworks" folder in the root of the .app package.

### Modifications to AIR SDK

We need to patch some files in AIR SDK. 

1. Copy adt.jar from **AIRSDK_patch** into the corresponding folder in your AIR SDK.
2. Delete ld64 in your AIR SDK from `/lib/aot/bin/ld64/ld64`
3. in Terminal:
`ln -s /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld /PATH/TO/YOUR/AIRSDK_32/lib/aot/bin/ld64/ld64` 