WebViewANE supports two-way communication between Actionscript and Javascript running in the webView.

Javascript can be called as 'fire-and-forget' or we can use an Actionscript closure (i.e. function) to receive the result

### Example - Call Javascript function on page
Calls Javascript function passing 3 args. Javascript function returns an object which is automatically mapped to an
     Actionscript Object


```actionscript
webView.callJavascriptFunction("as_to_js",asToJsCallback,1,"a",77);

public function asToJsCallback(jsResult:JavascriptResult):void {
    trace("asToJsCallback");
    trace("jsResult.error", jsResult.error);
    trace("jsResult.result", jsResult.result);
    trace("jsResult.message", jsResult.message);
    trace("jsResult.success", jsResult.success);
    var testObject:* = jsResult.result;
    trace(testObject);`
}
```
```javascript
// function in HTML page
function as_to_js(numberA, stringA, numberB) {
    var person = {
        name: "Jim Cowart",
        response: {
            name: "Chattanooga",
            population: 167674
        }
    };
    return person;
}
```

### Example - Evaluate javascript
```actionscript
// Set the body background to yellow. No result expected
webView.evaluateJavascript('document.getElementsByTagName("body")[0].style.backgroundColor = "yellow";');
```


### Example - Call Actionscript from Javascript
```actionscript
// addcallback in ActionScript **BEFORE** .init() is called
webView.addCallback("js_to_as", jsToAsCallback);

public function jsToAsCallback(asCallback:ActionscriptCallback):void {
   trace("asCallback.args", asCallback.args);
   trace("asCallback.functionName", asCallback.functionName);
   trace("asCallback.callbackName", asCallback.callbackName);
}
```

```javascript
// JavaScript code
const isCef = (navigator.vendor === "Google Inc.");
const isEdge = /Edge/.test(navigator.userAgent);
const webViewANEWrapper = {
    postMessage: function (message) {
        if (isCef) {
            webViewANE.postMessage(message);
        } else if (isEdge) {
            window.external.notify(JSON.stringify(message));
        } else {
            window.webkit.messageHandlers.webViewANE.postMessage(message);
        }
    }
};

function getWebviewANE() {
    return webViewANEWrapper;
}

document.addEventListener('DOMContentLoaded', function(){
    if (isCef) {
        // Important: CefSharp binding must now be performed async
        (async () => {
            await window.CefSharp.BindObjectAsync("webViewANE", "bound").then(function (res) {
                 console.log("webViewANE bind success:", res.Success);
            });
        })();
    }
});
var messageToPost = {
     'functionName': 'js_to_as',
     'callbackName': 'jsCallback',
     'args': [1, 'I am a string', false]
};
getWebviewANE().postMessage(messageToPost);
```

