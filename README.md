# mock.shop starter

**A Shopify Hydrogen storefront that runs the moment you clone it.** No store, no token, no account. It reads [mock.shop](https://mock.shop/?utm_source=docs), a real Storefront API with more than 100 fictional catalogs to build against.

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md) [![Hydrogen 2026.4](https://img.shields.io/badge/Hydrogen-2026.4-95BF47?logo=shopify&logoColor=white)](https://shopify.dev/docs/storefronts/headless/hydrogen) ![Node 22 or 24](https://img.shields.io/badge/Node-22%20%7C%2024-339933?logo=node.js&logoColor=white)

[![Run in CodeSandbox](https://img.shields.io/badge/Run%20in-CodeSandbox-151515?logo=codesandbox&logoColor=white)](https://codesandbox.io/s/github/Shopify/mock-shop-starter) [![Browse in StackBlitz](https://img.shields.io/badge/Browse%20in-StackBlitz-1269D3?logo=stackblitz&logoColor=white)](https://stackblitz.com/github/Shopify/mock-shop-starter) [![Browse in Bolt](https://img.shields.io/badge/Browse%20in-Bolt-000000?logo=bolt&logoColor=white)](https://bolt.new/github.com/Shopify/mock-shop-starter)

<!-- Deploy with Vercel: GA Hydrogen targets Oxygen. Decision pending on linking Hydrogen's preview Next.js template here. -->

<table>
  <tr>
    <td width="50%"><img src=".github/assets/store-default.jpg" alt="Products page of the default mock.shop store: slides, sweatpants, t-shirts, and hoodies" width="100%"><br><sub><code>mock.shop</code> · the default</sub></td>
    <td width="50%"><img src=".github/assets/store-pets.jpg" alt="Products page of Paws and Whimsy: pet beds and carriers" width="100%"><br><sub><code>pets.mock.shop</code></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/store-coffee.jpg" alt="Products page of Sunbeam Brew Co.: coffee bags, mugs, and pour-over gear" width="100%"><br><sub><code>coffee.mock.shop</code></sub></td>
    <td width="50%"><img src=".github/assets/store-keyboards.jpg" alt="Products page of ClickyCanvas: keyboard frames, switches, and keycaps" width="100%"><br><sub><code>mechanical-keyboards.mock.shop</code></sub></td>
  </tr>
</table>

Same project, four stores. The only difference between these screenshots is one line in `.env`.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>⚡ Zero setup</h3>
      Clone, install, run. mock.shop is a public Storefront API, so there's nothing to sign up for and no token to paste.
    </td>
    <td width="33%" valign="top">
      <h3>🏪 100+ stores</h3>
      Candles, coffee, pets, telescopes, typewriters. Pick the catalog that looks like what you're building and switch with one variable.
    </td>
    <td width="33%" valign="top">
      <h3>🤖 Agent-ready</h3>
      <code>AGENTS.md</code>, <code>llms.txt</code>, and Cursor rules already know how mock.shop works, so Claude Code, Cursor, and Copilot do too.
    </td>
  </tr>
</table>

## Quickstart

**Requirements:** Node.js 22 or 24.

```bash
git clone https://github.com/Shopify/mock-shop-starter.git my-store
cd my-store
cp .env.example .env
npm install
npm run dev
```

Open http://localhost:3000. You're browsing the default mock.shop store: sneakers, hoodies, t-shirts, and slides.

<details>
<summary>Prefer a scaffolder?</summary>
<br>

Shopify's own scaffolder produces this same project in mock mode:

```bash
npm create @shopify/hydrogen@latest -- --mock-shop
```

Or point it at this repository:

```bash
npm create @shopify/hydrogen@latest -- --template Shopify/mock-shop-starter
```

</details>

## Pick a store

The starter uses the default apparel catalog at `mock.shop`. To find a different catalog, [browse published stores](https://mock.shop/docs/get-started?utm_source=docs#choose) or search the public directory by product description. Replace `pet supplies` with the products you want to build against.

```sh
curl --fail-with-body -sS https://mock.shop/api/public/graphql \
  -H 'Content-Type: application/json' \
  --data-binary @- <<'JSON'
{
  "query": "query FindCatalogs($query: String!) { shopDirectory { search(query: $query, limit: 3) { name shortDescription storefrontApiUrl } } }",
  "variables": { "query": "pet supplies" }
}
JSON
```

Choose a match from `data.shopDirectory.search`. If none fit, try a broader description. Set `PUBLIC_STORE_DOMAIN` in `.env` to the hostname from the selected `storefrontApiUrl`. For example, `https://pets.mock.shop/api` gives this setting.

```bash
PUBLIC_STORE_DOMAIN=pets.mock.shop
```

Leave `PUBLIC_STOREFRONT_API_TOKEN` unset and restart the dev server. Each store describes its own categories, collections, and product counts at `https://<store>.mock.shop/llms.txt`.

## What works, and what doesn't

mock.shop is for building, not for selling.

| | |
| --- | --- |
| ✅ Products, collections, search, menus, images, prices | Everything the Storefront API serves, with realistic fictional data |
| ✅ Carts | Add, update, and remove lines. Build the whole shopping flow |
| 🎭 Checkout | Mocked. The cart hands off to a demo checkout page. No payment is taken and no order is placed |
| ❌ Customer accounts | The Customer Account API isn't available, so **Sign in** and the `/account` routes error until you connect a real store |

## Connect a real store

When you're ready to sell, link the project to your Shopify store and pull its credentials. Nothing else changes.

```bash
npx shopify hydrogen link
npx shopify hydrogen env pull
```

Then deploy to [Oxygen](https://shopify.dev/docs/storefronts/headless/hydrogen/deployments), Shopify's hosting for Hydrogen storefronts:

```bash
npx shopify hydrogen deploy
```

## Built for coding agents

Point your agent at [`llms.txt`](llms.txt) or [`AGENTS.md`](AGENTS.md). Both explain the store catalog, how to switch stores, and what mock.shop can't do, so the agent queries real data instead of inventing products. If you use the [Shopify AI Toolkit](https://shopify.dev/docs/apps/build/ai-toolkit), its Hydrogen and Storefront GraphQL instructions already point at mock.shop.

The full guide is [About mock.shop](https://shopify.dev/docs/storefronts/headless/mock-shop) on shopify.dev.

## What's inside

Shopify's Hydrogen skeleton template, unchanged, plus a few files that teach it about mock.shop.

```
├── app/                      Hydrogen skeleton: routes, components, GraphQL fragments
├── AGENTS.md                 What agents need to know about mock.shop (CLAUDE.md points here)
├── llms.txt                  The same, in the llms.txt convention
├── .cursor/rules/            Cursor rule for mock.shop
└── .env.example              SESSION_SECRET plus the PUBLIC_STORE_DOMAIN store selector
```

The skeleton itself: React Router 7, Hydrogen, Oxygen, Vite, Shopify CLI, TypeScript, ESLint, Prettier, and GraphQL codegen.

## Staying fresh

The weekly skeleton sync re-scaffolds from the latest Hydrogen release and opens a pull request when the skeleton changes.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](.github/CONTRIBUTING.md).

## License

[MIT](LICENSE.md) · Copyright 2026-present, Shopify Inc.
