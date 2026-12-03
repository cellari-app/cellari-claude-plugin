# Cellari

Cellari helps winemakers and cellar teams keep track of their production records. With the Cellari plugin, you can ask Claude what needs attention, look up the history of a wine batch, review lab results or check stock. You can also prepare changes such as a round of cellar readings. When your Claude app shows the Cellari card, review the draft and use the card's save button, or choose **Cancel** to discard it.

## Connect your account

1. Open the plugin in Claude or Cowork and choose **Connect** under **Connectors**. If you are on a managed Claude team, your organization owner may need to add the connector first. In Claude Code, open `/mcp` and follow the sign-in prompt for Cellari.
2. Sign in with your Cellari account. You need to be a member of a winery with the Cellari AI assistant enabled. The winery's plan and your role determine which records and actions you can use.
3. If you work at more than one winery, ask Claude which winery it is using or tell it which one to use. Cellari remembers the selection for Claude.

## Try asking

- “Which batches need attention today? Tell me why each one is on the list.”
- “Show the history of batch RC-26-01. Include any additions and transfers.”
- “Prepare today's cellar readings for tank T-04. The temperature was 21 °C and the reading was 12 °Bx.”

Use the batch and tank codes from your winery. To approve a prepared change, use a Claude app that shows the Cellari approval card. If the card is unavailable, open Cellari to enter the change yourself.

## Data and privacy

The plugin connects Claude to the Cellari server at `https://mcp.cellari.app/mcp`. Your sign-in is handled by Cellari's sign-in provider, Clerk. Claude sends Cellari the details needed for each request and receives the results, which can include winery records and contact details your role permits you to see. The plugin includes the connector address and a winery workflow skill. It runs no local scripts and installs no software dependencies.

To disconnect, remove the Cellari connection in your Claude settings. Information you use in Claude is handled under the terms and settings for your Claude account. [Cellari privacy policy](https://www.cellari.app/en/privacy-policy) · [Cellari terms of use](https://www.cellari.app/en/terms-of-use) · [Anthropic privacy policy](https://www.anthropic.com/legal/privacy)

For help with sign-in, plans or winery access, contact Cellari. [Contact Cellari support](https://www.cellari.app/en/contact)
