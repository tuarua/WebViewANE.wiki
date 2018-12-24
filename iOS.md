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

### Modifications to the AIR SDK

For iOS we need some additions to the AIRSDK. 

Copy the files from **AIRSDK_additions** into the corresponding folders in your AIRSDK.