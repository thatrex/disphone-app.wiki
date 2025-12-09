> [!NOTE]  
> **If you don't manage a PBX you should ignore this page.**

This page goes over how to configure your PBX for Disphone (and other WebRTC softphones.)

# [FreePBX](https://freepbx.org/)

## Creating Extensions

To generate preconfigured WebRTC extensions for all users (with a linked extension) we utilise FreePBX's UCP phone feature.

[Use this guide if you would like to create dedicated extensions.](https://webrtcclient.com/integrations-guides/integration-guide-for-freepbx/) (instructions applicable for v16)

### Enabling UCP Phone For All Users

<details>
<summary><b>Instructions</b></summary>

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

[[images/enabling_ucp_phone_for_all_users_1.png]]

</details>

<details>
<summary><b>Screenshot:</b> Steps 4 to 7</summary>

[[images/enabling_ucp_phone_for_all_users_2.png]]

</details>

### Acquiring WebRTC Extension Secret

> [!WARNING]  
> **Modifying the UCP phone extension beyond changing the Secret and Display Name will likely cause issues.** All other changes should be made to the main extension.

<details>
<summary><b>Instructions</b></summary>

1. In the global search enter 99 then select an extension. If your extension is 1001 you are looking for 991001.
   [[images/freepbx_global_searching_99.png]]
2. Copy the Secret.

</details>

## Set Default Voicemail Extension

This is so your users won't need to manually set their Voicemail Number.

<details>
<summary><b>Instructions</b></summary>

1. Goto **Admin > Config Edit**.
2. Locate `pjsip_custom_post.conf`.
3. Copy and paste `default_voicemail_extension=*97` into the file.
4. Save file and Apply Config.

</details>

# [VitalPBX](https://vitalpbx.com/)

> [!IMPORTANT]  
> The following article is out of date. **Skip step 4 & 5 when configuring VitalPBX 4 or newer.**

> [!CAUTION]  
> **WebRTC devices bypass the per extension simultaneous call limit.** This is most likely a VitalPBX bug.

[Configuring VitalPBX for WebRTC Clients](https://vitalpbx.com/blog/configuring-vitalpbx-for-webrtc-clients/)
