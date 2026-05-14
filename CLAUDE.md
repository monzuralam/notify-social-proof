# Notify Social Proof — AI Context File

---

## 🏗️ Project Setup

| বিষয় | মান |
|---|---|
| App Name | Notify Social Proof |
| Type | Shopify Public App (App Store) |
| Framework | **React Router v7** (shopify app init দিয়ে scaffold করা) |
| Language | **JavaScript** (TypeScript নয়) |
| UI Library | **Polaris Web Components** (`s-page`, `s-button`, `s-section` ইত্যাদি) |
| Database | **Prisma + SQLite** (dev), PostgreSQL (production) |
| Shopify Package | `@shopify/shopify-app-react-router` |
| Build Tool | **Vite** |
| Extensions | Theme App Extension (storefront widget) |

---

## ⚠️ Critical Rules — সবসময় মনে রাখবে

### ✅ সঠিক import
```js
// React Router
import { useLoaderData, useNavigate, useSubmit, redirect } from "react-router";
import { json } from "react-router"; // যদি দরকার হয়

// Shopify server
import { authenticate, login } from "../shopify.server.js";
import { boundary } from "@shopify/shopify-app-react-router/server";

// Shopify React
import { AppProvider } from "@shopify/shopify-app-react-router/react";

// Prisma
import prisma from "../db.server.js";
```

### ❌ কখনো use করবে না
```js
// এগুলো পুরনো — use করবে না
import { ... } from "@remix-run/react";       // ❌
import { ... } from "@remix-run/node";        // ❌
import { ... } from "@shopify/shopify-app-remix"; // ❌
import { Page, Button } from "@shopify/polaris";  // ❌ (React Polaris নয়)
```

---

## 📁 Project Structure

```
notificationfic/
├── app/
│   ├── routes/
│   │   ├── app.jsx                        # App layout + nav (auth check)
│   │   ├── app._index.jsx                 # Dashboard
│   │   ├── app.campaigns.$id.jsx          # Campaign editor (new + edit)
│   │   ├── app.settings.jsx               # Widget settings
│   │   ├── app.billing.jsx                # Billing / plans
│   │   ├── api.widget.$shop.jsx           # Public API (no auth, CORS)
│   │   ├── auth.$.jsx                     # Auth handler
│   │   ├── auth.login/route.jsx           # Login page
│   │   ├── webhooks.orders.create.jsx     # Order webhook
│   │   ├── webhooks.orders.paid.jsx       # Order paid webhook
│   │   ├── webhooks.app.uninstalled.jsx   # App uninstall cleanup
│   │   ├── webhooks.app.scopes_update.jsx # Scopes update
│   │   ├── webhooks.customers.data_request.jsx # GDPR
│   │   ├── webhooks.customers.redact.jsx  # GDPR
│   │   ├── webhooks.shop.redact.jsx       # GDPR
│   │   ├── privacy.jsx                    # Public privacy policy
│   │   └── support.jsx                    # Public support page
│   ├── shopify.server.js                  # Shopify app config + webhooks
│   ├── db.server.js                       # Prisma client singleton
│   ├── routes.js                          # Route config (React Router)
│   └── root.jsx                           # Root layout
├── extensions/
│   └── social-proof-widget/
│       ├── assets/
│       │   ├── social-proof.js            # Storefront widget (vanilla JS IIFE)
│       │   └── icon.png                   # App icon 1200x1200px
│       └── blocks/
│           └── social-proof.liquid        # Theme App Extension block
├── prisma/
│   └── schema.prisma                      # Database schema
├── public/                                # Static files
├── shopify.app.toml                       # Shopify app config
├── vite.config.js                         # Vite build config
└── package.json
```

---

## 🗄️ Database Models (prisma/schema.prisma)

```prisma
model Session {
  id            String    @id
  shop          String
  state         String
  isOnline      Boolean   @default(false)
  scope         String?
  expires       DateTime?
  accessToken   String
  userId        BigInt?
  firstName     String?
  lastName      String?
  email         String?
  accountOwner  Boolean   @default(false)
  locale        String?
  collaborator  Boolean?  @default(false)
  emailVerified Boolean?  @default(false)
}

model Campaign {
  id        String   @id @default(cuid())
  shop      String
  name      String
  type      String   // "recent_purchase" | "live_visitors" | "low_stock" | "countdown" | "review"
  isActive  Boolean  @default(true)
  settings  String   @default("{}")
  position  String   @default("bottom-left")
  theme     String   @default("default")
  delay     Int      @default(3)
  duration  Int      @default(5)
  loopDelay Int      @default(10)
  pageRules String   @default("all")
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  views     Int      @default(0)
  clicks    Int      @default(0)
  @@index([shop])
}

model RecentOrder {
  id           String   @id @default(cuid())
  shop         String
  orderId      String
  customerName String
  city         String?
  country      String?
  productTitle String
  productImage String?
  productUrl   String?
  createdAt    DateTime @default(now())
  @@unique([shop, orderId])
  @@index([shop, createdAt])
}

model AnalyticsEvent {
  id         String   @id @default(cuid())
  shop       String
  campaignId String
  eventType  String   // "view" | "click" | "dismiss"
  page       String?
  createdAt  DateTime @default(now())
  @@index([shop, campaignId])
  @@index([shop, createdAt])
}

model WidgetSettings {
  id            String  @id @default(cuid())
  shop          String  @unique
  isEnabled     Boolean @default(true)
  globalCss     String?
  hideOnMobile  Boolean @default(false)
  excludedPages String  @default("[]")
  cookieExpiry  Int     @default(1)
}
```

---

## 🔌 shopify.server.js — Core Config

```js
import "@shopify/shopify-app-react-router/adapters/node";
import {
  ApiVersion,
  AppDistribution,
  DeliveryMethod,
  shopifyApp,
} from "@shopify/shopify-app-react-router/server";
import { PrismaSessionStorage } from "@shopify/shopify-app-session-storage-prisma";
import prisma from "./db.server.js";

const shopify = shopifyApp({
  apiKey: process.env.SHOPIFY_API_KEY,
  apiSecretKey: process.env.SHOPIFY_API_SECRET || "",
  apiVersion: ApiVersion.October25,
  scopes: process.env.SCOPES?.split(","),
  appUrl: process.env.SHOPIFY_APP_URL || "",
  authPathPrefix: "/auth",
  sessionStorage: new PrismaSessionStorage(prisma),
  distribution: AppDistribution.AppStore,
  future: { expiringOfflineAccessTokens: true },
  webhooks: {
    APP_UNINSTALLED: { deliveryMethod: DeliveryMethod.Http, callbackUrl: "/webhooks/app/uninstalled" },
    ORDERS_CREATE:   { deliveryMethod: DeliveryMethod.Http, callbackUrl: "/webhooks/orders/create" },
    ORDERS_PAID:     { deliveryMethod: DeliveryMethod.Http, callbackUrl: "/webhooks/orders/create" },
    CUSTOMERS_DATA_REQUEST: { deliveryMethod: DeliveryMethod.Http, callbackUrl: "/webhooks/customers/data_request" },
    CUSTOMERS_REDACT:       { deliveryMethod: DeliveryMethod.Http, callbackUrl: "/webhooks/customers/redact" },
    SHOP_REDACT:            { deliveryMethod: DeliveryMethod.Http, callbackUrl: "/webhooks/shop/redact" },
  },
  hooks: {
    afterAuth: async ({ session }) => {
      shopify.registerWebhooks({ session });
      await prisma.widgetSettings.upsert({
        where: { shop: session.shop },
        create: { shop: session.shop },
        update: {},
      });
    },
  },
});

export default shopify;
export const apiVersion = ApiVersion.October25;
export const addDocumentResponseHeaders = shopify.addDocumentResponseHeaders;
export const authenticate = shopify.authenticate;
export const unauthenticated = shopify.unauthenticated;
export const login = shopify.login;
export const registerWebhooks = shopify.registerWebhooks;
export const sessionStorage = shopify.sessionStorage;
```

---

## 🧩 Route Patterns

### Admin Route (auth required)
```jsx
// app/routes/app.example.jsx
import { useLoaderData } from "react-router";
import { boundary } from "@shopify/shopify-app-react-router/server";
import { authenticate } from "../shopify.server.js";
import prisma from "../db.server.js";

export const loader = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  const data = await prisma.campaign.findMany({ where: { shop: session.shop } });
  return { data };
};

export const action = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  const formData = await request.formData();
  // ... handle form
  return { success: true };
};

export default function ExamplePage() {
  const { data } = useLoaderData();
  return (
    <s-page heading="Example">
      {/* Polaris Web Components */}
    </s-page>
  );
}

export const headers = (headersArgs) => boundary.headers(headersArgs);
```

### Webhook Route
```jsx
// app/routes/webhooks.orders.create.jsx
import { authenticate } from "../shopify.server.js";
import prisma from "../db.server.js";

export const action = async ({ request }) => {
  const { topic, shop, payload } = await authenticate.webhook(request);
  // handle webhook...
  return new Response(null, { status: 200 });
};
```

### Public API Route (no auth, CORS)
```jsx
// app/routes/api.example.jsx
const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type",
};

export const loader = async ({ request, params }) => {
  if (request.method === "OPTIONS") return new Response(null, { status: 204, headers: CORS });
  return Response.json({ data: "..." }, { headers: CORS });
};
```

---

## 🎨 Polaris Web Components — চেনা components

```jsx
// Layout
<s-page heading="Title" back-action={JSON.stringify({ content: "Back", url: "/app" })}>
  <s-button slot="primary-action">Save</s-button>
  <s-section heading="Section Title">...</s-section>
  <s-section slot="aside" heading="Sidebar">...</s-section>
</s-page>

// Forms
<s-form-layout>
  <s-text-field label="Name" value={val} onChange={(e) => setVal(e.target.value)} />
  <s-select label="Type" value={val} onChange={(e) => setVal(e.target.value)}
    options={JSON.stringify([{ label: "Option", value: "opt" }])} />
  <s-checkbox label="Active" checked={bool} onChange={(e) => setBool(e.target.checked)} />
</s-form-layout>

// Display
<s-banner tone="info" title="Title">Message</s-banner>  // tone: info | warning | success | critical
<s-badge tone="success">Active</s-badge>
<s-stat heading="Views" value="1,234" label="last 30 days" />
<s-text fontWeight="bold" tone="subdued">Text</s-text>

// Layout helpers
<s-columns><s-column>...</s-column><s-column>...</s-column></s-columns>
<s-stack direction="inline" gap="base" align="space-between">...</s-stack>
<s-box padding="base" background="subdued" border-radius="base">...</s-box>

// Lists
<s-resource-list>
  <s-resource-item onClick={fn}>Content</s-resource-item>
</s-resource-list>
```

---

## 🔔 Notification Types

| Type | Icon | কাজ |
|---|---|---|
| `recent_purchase` | 🛍️ | Real order data থেকে — "Rahim K. from Dhaka purchased..." |
| `live_visitors` | 👥 | Simulated count — "47 people are viewing this" |
| `low_stock` | ⚡ | Settings থেকে stock count — "Only 3 left!" |
| `countdown` | ⏳ | Live timer — "Sale ends in 02:45:33" |
| `review` | ⭐ | Settings থেকে review — "Amazing product! — Sarah M." |

---

## 🌐 Storefront Widget (social-proof.js)

- **Type:** Vanilla JS IIFE — কোনো framework নেই
- **Load:** `defer` attribute দিয়ে
- **Config:** `window.__spfShop` এবং `window.__spfApiBase` (Liquid থেকে inject হয়)
- **API:** `GET /api/widget/{shop}` — campaign data fetch
- **Analytics:** `POST /api/widget/{shop}` — view/click/dismiss track
- **CSS prefix:** সব class `.spf-` দিয়ে শুরু
- **Error:** সব কিছু `try/catch` এ — storefront কখনো break হবে না
- **Design mode:** `window.Shopify?.designMode` check করে skip করে

---

## 📋 shopify.app.toml

```toml
name = "Notify Social Proof - Social Proof"
client_id = "YOUR_CLIENT_ID"
application_url = "https://YOUR-APP-URL.com"
embedded = true

[access_scopes]
scopes = "read_orders,read_products,read_inventory"

[webhooks]
api_version = "2025-10"

  [[webhooks.subscriptions]]
  topics = ["orders/create", "orders/paid"]
  uri = "/webhooks/orders/create"

  [[webhooks.subscriptions]]
  topics = ["app/uninstalled"]
  uri = "/webhooks/app/uninstalled"

  [[webhooks.subscriptions]]
  uri = "/webhooks/customers/data_request"
  compliance_topics = ["customers/data_request"]

  [[webhooks.subscriptions]]
  uri = "/webhooks/customers/redact"
  compliance_topics = ["customers/redact"]

  [[webhooks.subscriptions]]
  uri = "/webhooks/shop/redact"
  compliance_topics = ["shop/redact"]
```

---

## 🚀 Local Development

```bash
# ১. Dependencies install
npm install

# ২. Database তৈরি
npx prisma migrate dev --name init

# ৩. App run (Cloudflare tunnel auto-create হবে)
npm run dev
```

### .env
```env
SHOPIFY_API_KEY=your_client_id
SHOPIFY_API_SECRET=your_client_secret
SCOPES=read_orders,read_products,read_inventory
DATABASE_URL=file:./prisma/dev.db
NODE_ENV=development
```

---

## ✅ Shopify App Store Checklist

- [x] OAuth + Session storage
- [x] Polaris UI (Web Components)
- [x] App Bridge (embedded)
- [x] Webhooks: orders/create, orders/paid, app/uninstalled
- [x] GDPR webhooks: customers/data_request, customers/redact, shop/redact
- [x] Billing API (app.billing.jsx)
- [x] Privacy Policy page (/privacy)
- [x] Support page (/support)
- [x] shopify.app.toml configured
- [x] App icon 1200×1200px
- [ ] Performance test (Lighthouse score)
- [ ] App Store listing (Partner Dashboard)
- [ ] Test on development store before submit
