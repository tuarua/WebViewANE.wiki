#### Prerequisites

You will need:

- [wget](http://rudix.org/packages/wget.html)
- AIR 30

#### The ANE + Dependencies
From the command line cd into /example and run:
````shell
bash get_dependencies.sh
`````

````xml
<extensions>
<extensionID>com.tuarua.CommonDependencies</extensionID>
</extensions>
`````
````actionscript
private var commonDependenciesANE:CommonDependencies = new CommonDependencies();
`````
