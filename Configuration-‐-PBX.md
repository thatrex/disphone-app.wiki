> [!NOTE]  
> **If you don't manage a PBX you should ignore this page.**

This page goes over how to setup a WebRTC extension/device that can be used with DisPhone (and other WebRTC softphones.)

# [FreePBX](https://freepbx.org/)

## Method 1: Per Extension Configuration

> [!TIP]  
> **You probably want to use [Method 2](#method-2-use-ucp-phone-extensions) for anything more than a test extension.**

[Integration guide for FreePBX v15](https://webrtcclient.com/integrations-guides/integration-guide-for-freepbx/) (instructions applicable for v16)

## Method 2: UCP Phone Extensions

This method utilises the FreePBX's UCP phone feature to generate preconfigured WebRTC sister extensions for all users with a linked extension.

### Enabling UCP Phone For All Users

<details>
<summary><b>Instructions</b></summary>

**_Accompanying screenshots found below._**

1. Goto **Admin > User Management**.
2. Select the **Groups** Tab.
3. Click on the edit button for the **All Users** group.
4. Select the **UCP** tab.
5. Select the **Phone** nested tab.
6. Set **Enable Phone** to **Yes**.
7. Click **Submit** then **Apply Config**.

</details>

<details>
<summary><b>Screenshot:</b> Steps 1 to 3</summary>

[[_Images/enabling_ucp_phone_for_all_users_1.png]]

</details>

<details>
<summary><b>Screenshot:</b> Steps 4 to 7</summary>

[[_Images/enabling_ucp_phone_for_all_users_2.png]]

</details>

### Acquiring WebRTC Sister Extension Secret

> [!WARNING]  
> **Modifying the sister extension beyond changing the Secret and Display Name will likely cause issues.** All changes should be made to the main extension.

<details>
<summary><b>Instructions</b></summary>

1. In the global search enter 99 then select an extension. If your extension is 1001 you are looking for 991001.
   [[_Images/freepbx_global_searching_99.png]]
2. Copy the Secret.

</details>

# [VitalPBX](https://vitalpbx.com/)

> [!IMPORTANT]  
> The following article is out of date. **Skip step 4 & 5 when configuring VitalPBX 4 or newer.**

> [!CAUTION]  
> **WebRTC devices bypass the per extension simultaneous call limit.** This is most likely a VitalPBX bug.

[Configuring VitalPBX for WebRTC Clients](https://vitalpbx.com/blog/configuring-vitalpbx-for-webrtc-clients/)
