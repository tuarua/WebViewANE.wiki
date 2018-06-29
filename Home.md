Welcome to the WebViewANE wiki!

### Why ?
This Air Native Extension provides a more modern webView than is currently available in AIR. 
The existing webkit used in HTMLLoader is very dated. StageWebView uses the system web control which on Windows is also very dated. 

### Feature Comparison

|| Windows Chromium | Windows EdgeView | OSX| iOS | Android |
| ------| ------ | ------ | ------ | ------ | ------ |
| Engine | [CefSharp WinForms](https://github.com/cefsharp/CefSharp) | [WPF WebView](https://github.com/Microsoft/WindowsCommunityToolkit/blob/master/docs/controls/WebView.md) | [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) | [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) | [Android WebView](https://developer.android.com/reference/android/webkit/WebView) |
| Load Web| Y | Y | Y | Y | Y |
| Load Local Files| Y | N/A | Y | Y | Y |
| Load HTML| Y | N/A | Y | Y | Y |
| Print | Y | N/A | N/A | N/A | N/A |
| Print PDF | Y | N/A | N/A | N/A | N/A |
| Clear cache | Y | N/A | Y | Y | Y |
| Multi-tab | Y | N/A | Y | N/A | N/A |
| Capture Bitmap | Y | N/A | Y | Y | Y |
| JS->AS | Y | N/A | Y | Y | Y |
| AS->JS | Y | N/A | Y | Y | Y |
| Dev Tools | Y | N/A | Y | Y | Y |
| Magnify | Y | N/A | Y | Y | Y |
| History List| N/A | N/A | Y | Y | N/A |
