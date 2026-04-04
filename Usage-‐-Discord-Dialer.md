> [!IMPORTANT]
> **Sorry, this feature is currently broken.**

Controlled with a single button, the Discord Dialer feature lets you use an alt or bot account to dial in Discord voice chat. No need to worry about audio routing, everything is handled for you.

[[images/disphone_discord_dialer_button.png]]

[[images/disphone_discord_example.png]]

# Get Started

1. Enter the required details into Disphone's Discord Dialer settings. [Find out how here.](Configuration-‐-Discord-Dialer)
2. Click the now visible Discord Dialer button at the top right of Disphone. The button should start [blinking every 1 second](#indicator-codes).
3. Join a voice channel. The dialer account should join immediately after.
4. You can now dial like normal.

Trouble? [Checkout Troubleshooting](#troubleshooting).

# Indicator Codes

<!-- prettier-ignore-start -->
```yaml
Blink 1.0s : Waiting 
Blink 0.1s : Connecting
Solid Blue : Connected
Solid Red  : Failed
```
<!-- prettier-ignore-end -->

# Troubleshooting

Common **P**roblems, possible **I**ssues and maybe **S**olutions.

**P:** Dialer immediately fails when attempting to start.  
**I:** The bot token is invalid or expired.  
**S:** Ensure you copied the whole token and only the token otherwise re-acquire the token.

**P:** Dialer doesn't join voice channel when I join.  
**I:** Dialer is not in a mutual server with your account.  
**I:** Dialer doesn't have permissions view or connect to voice channel.  
**I:** The User ID you entered in Disphone's Discord Dialer settings doesn't match your accounts User ID.

**P:** Dialer can't hear one or more users.  
**I:** [This is a known issue.](https://github.com/thatrex/disphone-app/issues/19) Any help fixing it would be appreciated.  
**S:** Dialer or affected users can leave and re-join the channel to resolve the issue.
