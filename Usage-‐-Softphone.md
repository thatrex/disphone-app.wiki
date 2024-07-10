# Installation

As of now DisPhone does not have a native app; however, it can be installed using the following methods.

## Chrome

1. Go to [DisPhone.com](https://disphone.com/).
2. Click the kebab (3 dot) menu button.
3. Click on **Save and share**.
4. Click on **Install page as app**.
5. Follow the prompts to install the webpage.

## Firefox ([Bookmarklet](https://wikipedia.org/wiki/Bookmarklet))

Firefox does not let you install websites as apps. However, you can use a bookmarklet to open DisPhone in a window independent of the browser. To do this, create a new bookmark with the following as the URL.

<!-- prettier-ignore-start -->
```js
javascript:void(open('https://disphone.com/app','_blank','width=1000,height=294,noreferrer'))
```
<!-- prettier-ignore-end -->

## Webapp Management Tools

These tools enable you to install any website as an app.

-   [Progressive Web Apps for Firefox](https://pwasforfirefox.filips.si/)
-   [Webapp Manager](https://github.com/linuxmint/webapp-manager)

# Troubleshooting

Common **P**roblems, possible **I**ssues and maybe **S**olutions.

**P:** Softphone profile Failed.  
**I:** Server is invalid.  
**I:** Your IP is blocked.  
**S:** Ensure your IP is unblocked and server is correct.

**P:** Softphone profile Connected (not Registered); Calls fail immediately with `401 Unauthorised`.  
**I:** Your username or password do not match.  
**S:** Ensure your password and username is correct.

**P:** Calls fail immediately with `488 Not acceptable here`.  
**I:** The extension you are using is not correctly configured for WebRTC.  
**S:** Ensure you are using a WebRTC compatible extension. Contact your PBX admin for more information.
