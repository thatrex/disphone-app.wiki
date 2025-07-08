# Installation

As of now DisPhone does not have a native app; however, it can be installed using the following methods.

## Chrome

1. Go to [DisPhone.com](https://disphone.com/).
2. Click the kebab (3 dot) menu button.
3. Click on **Save and share**.
4. Click on **Install page as app**.
5. Follow the prompts to install the webpage.

## Firefox

Firefox does not let you install websites as apps without using the [PWAsForFirefox](https://pwasforfirefox.filips.si/) extension. However, you can use a [bookmarklet](https://wikipedia.org/wiki/Bookmarklet) to open DisPhone in a window independent of the browser. To do this, create a new bookmark with the following as the URL.

<!-- prettier-ignore-start -->
```js
javascript:void(open('https://disphone.com/app','_blank','width=1000,height=294,noreferrer'))
```
<!-- prettier-ignore-end -->

# Troubleshooting

Common **P**roblems, possible **I**ssues and maybe **S**olutions.

**P:** Softphone profile Failed.  
**I:** Server is invalid; Your IP is blocked.  
**S:** Ensure your IP is not blocked and server is correct.

**P:** Softphone profile is Connected (not Registered.); Calls fail immediately with `401 Unauthorised`.  
**I:** Your username or password do not match.  
**S:** Ensure your password and username is correct.

**P:** Calls fail immediately with `488 Not acceptable here`.  
**I:** The extension you are using is not correctly configured for WebRTC.  
**S:** Ensure you are using a WebRTC compatible extension. Contact your PBX admin for more information.

**P:** Calls connect, but no media is transmitted.  
**I:** Media failed to establish.  
**S:** Depending on your network you may need a [STUN](https://developer.mozilla.org/en-US/docs/Glossary/STUN). You can try entering `stun.l.google.com:19302` into **STUN Server** under **Setttings > Softphone > Expert Settings** then refresh, otherwise contact your PBX admin.