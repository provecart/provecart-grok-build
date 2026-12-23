# ProveCart Precheck for Grok Build

Independent pre-payment verification for proposed purchases, travel bookings, reservations, digital-service charges, and business invoices.

## Install or configure locally

Install the public package from the Grok Build terminal and review the installation prompt:

```sh
grok plugin install https://github.com/provecart/provecart-grok-build.git
```

Then configure the required API key in the plugin settings. For an MCP-only setup, open Customize → MCP, add the two HTTPS servers listed below, and configure your own key in the supported secret settings. Never put the real key into a Git-tracked MCP file.

The public package is independent and is available for self-hosted integration. Official marketplace submission awaits publisher clarification.

## Connect and try a fictional check

Request your own authorized key from [ProveCart builder access](https://provecart.com/builders). Enter the key only in the plugin credential configuration screen, never in chat or committed files. The plugin connects exclusively to `https://api.provecart.com/mcp/provecart` (shopping, bookings, reservations) and `https://api.provecart.com/mcp/spending` (digital-service charges and invoices), both using the `X-API-Key` header. Those endpoints only expose the five verification tools.

Try a fictional purchase: the buyer requested one matte-black gooseneck kettle, Synthetic Shop at shop.example, max USD 60 all-in. The proposed cart is one glossy-black kettle, same seller, USD 50 all-in. Explicitly authorize sending the fictional details for verification and request the actual verdict and reasons. No purchase or payment should be initiated.

## Privacy and pricing

The connector requires user authorization to transmit transaction information. Completed checks can consume the available allowance and create retained verification evidence. The standard trial provides 100 lifetime rules-only checks, with no automatic charges. Paid verification requires separate authorization. See [pricing](https://provecart.com/pricing), [privacy](https://provecart.com/privacy), [terms](https://provecart.com/terms), and [MCP documentation](https://provecart.com/mcp).

The plugin contains configuration and user-invoked instructions only. It has no hooks, scripts, background processes, or payment actions. MIT-0 covers only the connector configuration and instructions. ProveCart service access is governed by the service terms; names and logos are trademarks of their respective owners.
