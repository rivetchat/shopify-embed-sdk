# Rivet Chat

> The AI shopping assistant that sells on the product page. Rivet queries your live data on every message — page-aware product cards, real-time inventory answers, and add-to-cart attribution.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![npm version](https://img.shields.io/npm/v/smartreply-chat.svg)](https://www.npmjs.com/package/smartreply-chat)

## Why

Most chatbots recite static FAQs and give shoppers stale prices or wrong stock. Rivet queries your **live product database**, so shoppers get accurate answers — and can add items to cart directly from the chat.

## Features

- 🛒 **Page-aware product cards** — on a product page, Rivet pitches the item the shopper is viewing, with Add to cart in the chat
- 📦 **Live inventory** — stock and availability checked in real-time from your database
- 📊 **Add-to-cart attribution** — dashboard tracks card views, clicks, and add-to-cart events
- ⚡ **Streaming replies** — customers see the first word in ~3 seconds
- 🔒 **Custom rules & data masking** — restrict the AI from sharing sensitive fields
- 🎯 **Lead capture built in** — collects emails for human follow-up

## Install

Rivet works with Shopify, WooCommerce, BigCommerce, Wix, Magento, and custom React/Next.js sites.

### Shopify (App Embed — recommended, no code)

1. Install Rivet Chat from the Shopify App Store
2. In Shopify admin → Themes → App embeds → enable Rivet
3. Save

### React / Next.js (npm package)

```bash
npm install smartreply-chat
```

```javascript
import { useEffect } from "react";
import SmartReply from "smartreply-chat";

export default function App() {
  useEffect(() => {
    SmartReply.init({
      tenantId: "t-xxxxxxxx", // from your Rivet dashboard
      server: "https://rivet-chat.com",
      platform: "custom",
      primaryColor: "#2563eb",
    });
  }, []);

  return null;
}
```

The widget mounts to `document.body`, outside React's virtual DOM. The package is SSR-safe and tree-shakeable.

### Custom sites / WooCommerce / BigCommerce / Wix / Magento

Paste this snippet before the closing `</body>` tag in your theme:

```html
<!-- Rivet AI customer service widget -->
<link rel="stylesheet" href="https://rivet-chat.com/static/chat.css?v=39">
<script src="https://rivet-chat.com/static/chat.js?v=39" defer></script>
<script>
window.addEventListener("DOMContentLoaded", function () {
  SmartReply.init({
    server: "https://rivet-chat.com",
    tenantId: "t-xxxxxxxx",
    title: "Customer Support",
    primaryColor: "#2563eb"
  });
});
</script>
```

Get your `tenantId` (format `t-xxxxxxxx`) from the Rivet dashboard after signing up at [rivet-chat.com](https://rivet-chat.com/).

## Custom cart integration (headless / self-hosted storefronts)

For custom storefronts, define `window.RivetChat.onAddToCart` **before** `SmartReply.init`. This wires the chat's product-card Add to cart button to your own cart:

```html
<script>
// Define RivetChat.onAddToCart BEFORE SmartReply.init
window.RivetChat = {
  onAddToCart: function (item) {
    // item fields: id, external_id, name, price, product_url, image_url, handle, variants
    return fetch("/api/cart/add", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      credentials: "same-origin",
      body: JSON.stringify({
        id: item.external_id || item.id,
        url: item.product_url,
        quantity: 1
      })
    }).then(function (r) {
      if (!r.ok) throw new Error("cart failed");
      // Open your side cart / update bag badge here
      if (window.MyStore && typeof window.MyStore.openCart === "function") {
        window.MyStore.openCart();
      }
    });
  }
};

window.addEventListener("DOMContentLoaded", function () {
  SmartReply.init({
    server: "https://rivet-chat.com",
    tenantId: "t-xxxxxxxx",
    platform: "custom"
  });
});
</script>
```

Without `onAddToCart`, the Add to cart button opens the product URL instead of adding to your cart.

## Configuration options

| Option | Description | Example |
|--------|-------------|---------|
| `server` | Backend server URL | `"https://rivet-chat.com"` |
| `tenantId` | Your store/tenant ID (format `t-xxxxxxxx`) | `"t-xxxxxxxx"` |
| `title` | Widget interface title | `"Customer Support"` |
| `primaryColor` | Chat bubble hex color | `"#2563eb"` |
| `platform` | Storefront platform | `"custom"` |

## Pricing

| Plan | Price | AI replies |
|------|-------|------------|
| Free trial | $0 / 3 days | Unlimited |
| Monthly | $19.90/mo | 3,000 |
| Quarterly | $49.90/qtr | 12,000 (+3,300 bonus) |
| Annual | $199/yr | Unlimited |

Full details: [rivet-chat.com/pricing](https://rivet-chat.com/pricing)

## Links

- 🌐 Website: [rivet-chat.com](https://rivet-chat.com/)
- 📖 Integrations: [rivet-chat.com/integrations](https://rivet-chat.com/integrations)
- 🛒 Custom Add to cart guide: [rivet-chat.com/integrations/custom-add-to-cart](https://rivet-chat.com/integrations/custom-add-to-cart)
- 📦 npm package: [smartreply-chat](https://www.npmjs.com/package/smartreply-chat)
- 💰 Pricing: [rivet-chat.com/pricing](https://rivet-chat.com/pricing)
- 📧 Email: support@rivet-chat.com

## License

MIT © [Rivet Chat](https://rivet-chat.com/)
