#### Prerequisites

You will need:

- [wget](http://rudix.org/packages/wget.html)
- AIR 30

#### The ANE + Dependencies
From the Terminal cd into /example and run:
````shell
bash get_dependencies.sh
`````

#### App.xml

````xml
<extensions>
    <extensionID>com.tuarua.WebViewANE</extensionID>
    <extensionID>com.tuarua.CommonDependencies</extensionID>
</extensions>
`````

CommonDependencies.ane contains required Swift libraries.
Although it contains no callable functions we must declare it before all other ANEs.

````actionscript
private var commonDependenciesANE:CommonDependencies = new CommonDependencies();
`````
