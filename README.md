# shopify-embed-sdk
Lightweight JS SDK to embed the Rivet AI shopping assistant on Shopify. Page-aware product cards, real-time inventory, ATC attribution.
# Rivet Chat Shopify Embed SDK

> Lightweight JavaScript SDK to embed the Rivet AI shopping assistant on any Shopify store. Page-aware product cards, real-time inventory answers, and add-to-cart (ATC) attribution.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Why

Most Shopify chatbots recite static FAQs and give shoppers stale prices or wrong stock levels. Rivet queries your **live product database**, so shoppers get accurate, up-to-date answers — and can add items to cart directly from the chat.

## Features

- 🔌 **2-minute install** — no theme code editing, or a 3-line script for custom themes
- 🛒 **Page-aware** — detects which product the shopper is viewing and shows the right product card
- 📦 **Real-time inventory** — answers stock and pricing from your live catalog
- 📊 **ATC attribution** — dashboard tracks card views, clicks, and add-to-cart events
- ⚡ **Streaming replies** — first token in ~3 seconds
- 🔒 **Data masking** — restrict the AI from sharing sensitive fields

## Quick start

### Option A: Shopify App Embed (recommended)

1. Install Rivet Chat from the Shopify App Store (pending review)
2. In Shopify admin → Themes → App embeds → enable Rivet
3. Done

### Option B: Manual script (custom themes)

Add this snippet before the closing `</body>` tag in your theme:

```html
<script
  src="https://cdn.rivet-chat.com/embed.js"
  data-store-id="YOUR_STORE_ID"
  async>
</script>
```

Get your `STORE_ID` from the Rivet Chat dashboard after signing up at [rivet-chat.com](https://rivet-chat.com/).

## Example

```js
// Initialize Rivet Chat
Rivet.init({
  storeId: 'YOUR_STORE_ID',
  // Optional: restrict sensitive fields
  dataMasking: ['cost_price', 'margin']
});

// Track add-to-cart events
Rivet.on('addToCart', (event) => {
  console.log('ATC from chat:', event.productId);
});
```

## Pricing

| Plan | Price | AI replies |
|------|-------|------------|
| Free trial | $0 / 3 days | Unlimited |
| Monthly | $19.90/mo | 3,000 |
| Quarterly | $49.90/qtr | 12,000 |
| Annual | $199/yr | Unlimited |

Full details: [rivet-chat.com/pricing](https://rivet-chat.com/pricing)

## Integrations

- **Shopify** (App Embed, no theme code edit)
- **WooCommerce**
- **BigCommerce**
- **Wix**
- **Magento**
- **React / Next.js** custom sites

## Documentation

Full docs: [rivet-chat.com/docs](https://rivet-chat.com/docs)

## Support

- 📧 Email: hi@rivet-chat.com
- 🌐 Website: [rivet-chat.com](https://rivet-chat.com/)

## License

MIT © [Rivet Chat](https://rivet-chat.com/)
