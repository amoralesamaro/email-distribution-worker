# Cloudflare Email Distribution Worker

This [Cloudflare Worker](src/index.js) forwards incoming mail to a small, fixed list of recipients. It skips any address that matches the original recipient, ignoring capitalization.

If one forward fails, the Worker still tries the remaining addresses. It then calls `setReject` with the failures. Earlier successful forwards may already have reached their recipients.

## Configuration

The three `example.com` addresses in `DISTRIBUTION_LIST` are placeholders. For a deployment, replace them with your own verified destinations in a private copy. Keep personal addresses out of the public repository.

## Deploy

With Node.js and npm installed, run these commands from the repository root.

```sh
npx wrangler login
npx wrangler deploy
```

In [Cloudflare Email Routing](https://developers.cloudflare.com/email-service/configuration/email-routing-addresses/), create a rule for the incoming address and choose **Send to a Worker**. Select the deployed Worker as the destination.
