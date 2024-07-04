# "Installation"

As of now DisPhone cannot be installed in the typical sense. While [PWA](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) support is planned you can do the following today.

## Webapp Management Tools

These tools enable you to install any website as an app.

-   [Progressive Web Apps for Firefox](https://pwasforfirefox.filips.si/)
-   [Webapp Manager](https://github.com/linuxmint/webapp-manager)

## [Bookmarklet](https://wikipedia.org/wiki/Bookmarklet) (Firefox)

Use a bookmarklet to open DisPhone in a window independent of the browser. To do this, create a new bookmark with the following as the URL:

<!-- prettier-ignore-start -->
```js
javascript:void(open('https://disphone.com/app','_blank','width=1000,height=294,noreferrer'))
```
<!-- prettier-ignore-end -->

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
