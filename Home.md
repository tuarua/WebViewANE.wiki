Welcome to the WebViewANE wiki!

### Why ?
This Air Native Extension provides a more modern webView than is currently available in AIR. 
The existing webkit used in HTMLLoader is very dated. StageWebView uses the system web control which on Windows is also very dated. 

### Feature Comparison

|| Windows Chromium | Windows EdgeView | macOS | iOS | Android |
| ------| ------ | ------ | ------ | ------ | ------ |
| Engine | [CefSharp WinForms](https://github.com/cefsharp/CefSharp) | [WPF WebView](https://docs.microsoft.com/en-us/windows/communitytoolkit/controls/wpf-winforms/webview) | [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) | [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) | [Android WebView](https://developer.android.com/reference/android/webkit/WebView) |
| Load Web|✓|✓|✓|✓|✓|
| Load Local Files|✓|✓|✓|✓|✓|
| Load HTML|✓|✓|✓|✓|✓|
| Print |✓||✓|||
| Print PDF|✓||✓|||
| Clear cache |✓|✓|✓|✓|✓|
| Multi-tab |✓||✓|||
| Capture Bitmap|✓||✓|✓|✓|
| JS->AS |✓|✓|✓|✓|✓|
| AS->JS |✓|✓|✓|✓|✓|
| Dev Tools |✓||✓|✓|✓|
| Magnify |✓||✓|✓|✓|
| History List|||✓|✓||