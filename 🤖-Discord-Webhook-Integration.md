If you would like to enable Discord Webhook Notifications, you can add the `DISCORD_WEBHOOK` secret to your Worker with the following command:

```
wrangler secret put DISCORD_WEBHOOK
```

After this, and redeploying, you will receive notifications on your Discord webhook when a link is requested.

**Note:** If there is an error in your configuration, your Worker may purposely error.