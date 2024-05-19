This page goes over how to acquire the details you need to use DisPhone's Discord Dialler Bot feature. Before you start checkout the differences between a Discord [bot](#discord-bot-dialler) and [user](#discord-user-dialler) dialler.

# Discord (Bot) Dialler

_the safe choice, perfect if you only dial in servers you're admin on_

## Pros & Cons

✔ Supported by discord.  
✔ Setup is relatively simple.  
✔ Instructions can be followed on a mobile device.  
❌ You will need to toggle your mute if you are already in a voice channel when starting the bot.  
❌ You will need to ask server admins to invite your dialler bot.

## Acquiring Your User ID

As you are using a bot account you can use your Discord Username. **Not Display or Nickname!**

## Acquiring Bot Account Token

1. In a browser, login to your discord account.
2. Go to https://discord.com/developers/applications.
3. Click **New Application**, complete the form then click **Create**.
4. Navigate to **Bot** in the sidebar.
5. Click **Reset Token**, then copy the token.
6. If you followed these steps correctly you now have the bot account token!

## Inviting Your Bot

1. Go to https://discord.com/developers/applications.
2. Select your application/bot.
3. Scroll down to **Application ID** and click **Copy**.
4. Replace `REPLACE_THIS_WITH_APPLICATION_ID` with the copied ID.
    ```
    https://discord.com/oauth2/authorize?client_id=REPLACE_THIS_WITH_APPLICATION_ID&permissions=0&scope=bot
    ```
5. You now have the bot invite link.

# Discord (User) Dialler

_the ideal choice, perfect for dialling everywhere_

## Pros & Cons

✔ You can simply join servers via the discord app.  
✔ No need to toggle your mute if you are already in a voice channel when starting the bot.  
❌ Setup is somewhat complicated.  
❌ Instructions require a non mobile device to follow.  
❌ Automated user accounts AKA self bots are forbidden by Discord "[and can result in an account termination if found.](https://support.discord.com/hc/en-us/articles/115002192352-Automated-user-accounts-self-bots)"

## Acquiring Your User ID

Please refer to the following from Discord's support article:

1. [How to Enable Developer Mode](https://support.discord.com/hc/en-us/articles/206346498#h_01HRSTXPS5CRSRTWYCGPHZQ37H)
2. [How to find a User ID number](https://support.discord.com/hc/en-us/articles/206346498#h_01HRSTXPS5H5D7JBY2QKKPVKNA)

## Acquiring User Account Token

> [!CAUTION]  
> **AN ACCOUNT TOKEN GIVES FULL CONTROL OF THE ACCOUNT!**  
> Should you accidentally leak a token it can be reset by changing the associated accounts password.

<details open>
<summary><b>Instructions</b></summary>

**_Accompanying screenshots found below._**

1. Using a desktop web browser, login to the alt account you want to use. Make one if you don't have.
2. Once logged in, open the browser dev tools by pressing <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>I</kbd>.
3. In the dev tools tab bar select **Networking**.
4. Click the clear button.
5. From the account, send a message in discord.
6. Locate and select an item in the table with the name **messages**.
7. A new panel should now be open, in that panel make sure you are in the **Headers** tab.
8. Scroll down until you see **Request Headers**.
9. Further scroll down until you get to **Authorization**. Select and copy the value.
10. If you followed these steps correctly you now have the account token!

</details>

<details>
<summary><b>Screenshot:</b> Chrome</summary>

[[_Images/acquire_account_token_chrome.png]]

</details>

<details>
<summary><b>Screenshot:</b> Firefox</summary>

[[_Images/acquire_account_token_firefox.png]]

</details>
