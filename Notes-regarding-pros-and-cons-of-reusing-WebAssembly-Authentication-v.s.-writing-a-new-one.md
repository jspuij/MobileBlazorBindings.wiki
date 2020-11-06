There are generally two ways to add Authentication to MobileBlazorBindings. I'll outline them below:

## Reuse Microsoft.AspNetCore.Components.WebAssembly.Authentication

This method involves adding a BlazorWebView component to an MBB application to handle the authentication using the existing library that is available for WebAssembly. The BlazorWebView will (at least) handle the redirect to the auth provider (in case of interactive login) and also has to handle the callbacks from the provider as well. Normal Blazor routing is used inside the WebView with a regular RemoteAuthenticationView that will handle callbacks and report on progress etc.

### pros

* We can reuse (hopefully in the near future) all of the WebAssembly authentication code and everything that is based upon it (like MSAL) and have it magically work with MBB with very little effort.
* The BlazorWebView can be entirely integrated inside the application. This gives ultimate control over the user experience inside the app. E.g. a new browser window won't be opened, no app switches, nothing will be placed on the Android (or iOS) OS navigation history stack unless you want to etc.
* Configuration will be identical with the same options (through appsettings, or a mobile equivalent) and the same (extension) method calls on the service collection during host building. This means that once you've mastered auth on WebAssembly, setup on MBB should be a breeze.

### cons

* It's a bit more brittle. There is not only interaction between JavaScript and Blazor, but also between Blazor and the WebView. E.g. Blazor uses a custom app scheme on iOS and Android. On iOS since v12 it is not allowed to redirect to a custom app scheme from the web. (This of course because these operating systems support custom app schemes to automatically open a native app on receiving such a URL). iOS has been steadily and silently blocking redirects in more and more cases with a custom scheme. We have a workaround now (by intercepting the redirect, and using NavigationManager to route it to Blazor ourselves) but who knows it will be blocked in the future. These blocks will not lead to an exception, you will just not receive the callback.
* Debugging of the JavaScript part of the app will have to take place using either Chrome/Edge for Android or Safari for iOS. You have to connect the browser remotely to the emulator or phone while you are debugging your application. Although this might be a familiar experience for Hybrid/Web developers, it might not be for Mobile Blazor Bindings developers who have never done something with Web Before.
* Most platforms sandbox the WebView which means some addins that are added to the system browser are not added to the WebView (most notably password managers). This might result in users having to copy paste passwords.
* We have to architect some new Components for Auth for the MBB part of an application. E.g. the current CascadingAuthenticationState component will start looking for an AuthenticationStateProvider, but since MBB does not support the same WebView routing, the RemoteAuthenticationStateProvider will fail because it needs a NavigationManager, and that is not available in the scope of an native MBB app. We might want to create an MbbAuthenticationStateProvider that will talk to the RemoteAuthenticationStateProvider inside the webview, but all this infrastructure is not there yet.
* The javascript oidc client does an authenticaion check inside an iframe all in JavaScript. This is why we are losing the authentication state and this is why the android and iOS browsers experience delays. There is no way to feed that redirect back to the browser. It's an XHR request. Capturing it and handling it from .NET is not possible. Interop-ing it to JavaScript feels very brittle. 
* It's against good security practice to NOT show the URL bar during redirect to external providers. This way there is no guard against MTM as users cannot see the URL.

## Write a new Mobile Blazor Bindings Authentication library using the .NET Oidc Client. 

This involves writing a new Authentication library that will use the .NET Oidc Client instead of the Javacript library that the WebAssembly library uses. The .NET Oidc Client requires you to either use manual mode (only requests are generated and replies handled, transporting those using a client and receiving callbacks is your own business) or use automatic mode, which requires you to implement an IBrowser interface. We could either implement IBrowser using our own webview (not neccesarily the blazor one) or we could use the system browsers on all platforms (all MBB Operating Systems have APIs).

### pros

* Debugging is easier as it is all .NET.
* When using the system browser it will be possible to write an MBB app that does not use a (Blazor)WebView at all. For people who do not want to use web technology or have never written a hybrid app, this might be an advantage / more appealing.
* We can use components like CascadingAuthenticationState and AuthorizeView inside MBB (they use renderfragments) and would not have to do anything other than implementing a decent AuthenticationStateProvider to have it work inside MBB. If you do use a WebView, the DI scope for the WebView is created as a child scope for the MBB renderer, so the Native AuthenticationStateProvider would be available inside the WebView as well free of charge. Auth inside the WebView would work without issues or with minimal effort.

### cons

* It will be a different API with different options as the .NET Oidc client has a non matching set of options compared to the Oidc client.
* More effort, we will have to write everything ourselves.
* We won't be able to leverage descendants of Microsoft.AspNetCore.Components.WebAssembly.Authentication for free (like MSAL).
* The Oidc client in Automatic mode does not report as much progress as the javascript version, so the AuthenticationView that we'd have to develop will not be able to communicate as much progress, unless we use manual mode, which is even more work.
* Using the webview instead of the system browser to implement IBrowser will import the same disadvantages as the BlazorWebView has (redirect issues, no addins).
