# Update your Netlify site

The screenshot errors are 404 responses from missing /api/nd-roads and /api/flights routes. They are different from an upstream provider being unavailable.

## Full features

1. Unzip the new package.
2. Put its contents in the Git repository connected to your existing Netlify site. Keep index.html, netlify.toml and netlify/ at the repository root.
3. Trigger a Netlify deployment from that repository. Leave the build command empty and use a dot (.) as the publish directory.
4. Confirm that Netlify deployed the feeds Edge Function for /api/*.
5. Reload your site. Try ND roads, aircraft and illness reports.

A manual drag-and-drop HTML upload does not deploy the included Edge Function. If you previously uploaded only HTML, use Netlify's import-from-Git route to deploy the full package. Your ChatGPT-hosted site and your Netlify site are separate deployments.

## HTML-only fallback

This update can try the public aircraft provider directly when the hosted aircraft route returns 404. Browser restrictions and provider availability may still prevent that request. Missing ND road routes open the official ND Roads viewer instead of leaving an empty road layer. Official map and camera source links remain available. COVID/flu/RSV live wastewater reports and the full ship service need the server function. The saved overall-illness snapshot is clearly dated when used.

Opening the HTML as a file on your computer has additional browser restrictions. Internet access is still needed for weather, imagery and maps. Native private ChatGPT access does not transfer to Netlify; manage Netlify privacy separately.
