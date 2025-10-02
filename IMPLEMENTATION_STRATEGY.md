# Purchase Pause - Implementation Strategy

## Research-Backed Answers to Key Questions

### 1. How Will the Intervention Appear?

**Recommended: Hybrid Approach (Side Panel + Content Overlay)**

Based on Chrome extension best practices research:

#### **Primary Method: Side Panel (Chrome's Recommended Approach)**
- **Why**: Chrome's Side Panel API provides persistent experience, spacious UI, and better privacy
- **When**: User can manually open side panel to track spending, review decisions, adjust settings
- **Advantages**:
  - More real estate than popups
  - Doesn't interrupt browsing flow
  - Persists across page navigation
  - No host permissions required (privacy win)
  - Matches Crisis Helper's architecture

#### **Secondary Method: Content Script Overlay (For Immediate Intervention)**
- **Why**: Intervene at the exact moment of purchase decision
- **When**: Triggered when user clicks "Add to Cart" or "Buy Now" buttons
- **Implementation**: Inject a modal overlay directly on the shopping page
- **Advantages**:
  - Catches impulse at critical moment
  - Context-aware (user sees product they're about to buy)
  - More attention-grabbing than side panel

#### **User Flow:**
```
User clicks "Add to Cart"
→ Content script intercepts click
→ Modal overlay appears on page (semi-transparent background)
→ User completes intervention OR bypasses
→ If completed: Side panel opens with tracking data
→ Click is allowed/blocked based on user decision
```

---

### 2. How to Detect Shopping Sites and Buttons?

**Multi-Layered Detection Strategy**

#### **Layer 1: Schema.org Product Structured Data (MOST RELIABLE)**

**What it is:**
- Industry standard for e-commerce product markup
- 45+ million websites use Schema.org
- Provides structured product data in JSON-LD, Microdata, or RDFa format

**How to detect:**
```javascript
// Check for Schema.org Product structured data
function detectProductPage() {
  // Method 1: JSON-LD
  const jsonLdScripts = document.querySelectorAll('script[type="application/ld+json"]');
  for (let script of jsonLdScripts) {
    try {
      const data = JSON.parse(script.textContent);
      if (data['@type'] === 'Product' ||
          (Array.isArray(data['@graph']) &&
           data['@graph'].some(item => item['@type'] === 'Product'))) {
        return {
          isProduct: true,
          name: data.name,
          price: data.offers?.price,
          currency: data.offers?.priceCurrency
        };
      }
    } catch(e) {}
  }

  // Method 2: Microdata
  const productMicrodata = document.querySelector('[itemtype*="schema.org/Product"]');
  if (productMicrodata) {
    return {
      isProduct: true,
      name: productMicrodata.querySelector('[itemprop="name"]')?.textContent,
      price: productMicrodata.querySelector('[itemprop="price"]')?.textContent
    };
  }

  return { isProduct: false };
}
```

**Advantages:**
- ✅ Works across 45M+ domains automatically
- ✅ Provides product name, price, currency data
- ✅ No whitelist needed
- ✅ Industry standard (Amazon, Shopify, WooCommerce all use it)
- ✅ Future-proof (standardized format)

#### **Layer 2: Button Selector Heuristics (FLEXIBLE)**

**Common patterns across e-commerce sites:**
```javascript
// Multi-pattern button detection
const ADD_TO_CART_SELECTORS = [
  // Common button text patterns (case-insensitive)
  'button:contains("add to cart")',
  'button:contains("add to bag")',
  'button:contains("buy now")',
  'button:contains("purchase")',
  'input[value*="add to cart"]',
  'a:contains("add to cart")',

  // Common class patterns
  '.add-to-cart',
  '.addtocart',
  '.add-cart',
  '.btn-add-cart',
  '.product-add-cart',
  '.buy-now',

  // Common ID patterns
  '#add-to-cart',
  '#addToCart',
  '#buy-now',

  // Form submit buttons on product pages
  'form[action*="cart"] button[type="submit"]',
  'form[action*="add"] button[type="submit"]',

  // ARIA labels (accessibility-friendly detection)
  'button[aria-label*="add to cart"]',
  'button[aria-label*="add to bag"]',
];

function findAddToCartButtons() {
  const buttons = [];

  // Text content search
  document.querySelectorAll('button, input[type="submit"], a.button').forEach(el => {
    const text = el.textContent.toLowerCase().trim();
    const value = el.getAttribute('value')?.toLowerCase() || '';
    const ariaLabel = el.getAttribute('aria-label')?.toLowerCase() || '';

    if (text.includes('add to cart') ||
        text.includes('add to bag') ||
        text.includes('buy now') ||
        value.includes('add to cart') ||
        ariaLabel.includes('add to cart')) {
      buttons.push(el);
    }
  });

  // Class/ID search
  ADD_TO_CART_SELECTORS.forEach(selector => {
    try {
      document.querySelectorAll(selector).forEach(el => {
        if (!buttons.includes(el)) buttons.push(el);
      });
    } catch(e) {}
  });

  return buttons;
}
```

#### **Layer 3: URL Pattern Whitelist (OPTIONAL ENHANCEMENT)**

For popular sites with known patterns:
```javascript
const ECOMMERCE_PATTERNS = {
  amazon: {
    urlPattern: /amazon\.(com|co\.uk|ca|de|fr)/,
    productPattern: /\/dp\/|\/gp\/product\//,
    cartButton: '#add-to-cart-button, input[name="submit.add-to-cart"]'
  },
  ebay: {
    urlPattern: /ebay\.(com|co\.uk|ca|de|fr)/,
    productPattern: /\/itm\//,
    cartButton: '.ux-call-to-action__cell a, .vi-acc-btn-container button'
  },
  shopify: {
    urlPattern: /myshopify\.com|\.shopify\./,
    productPattern: /\/products\//,
    cartButton: '[name="add"], button[type="submit"].product-form__submit'
  },
  etsy: {
    urlPattern: /etsy\.com/,
    productPattern: /\/listing\//,
    cartButton: '[data-buy-box-add-to-cart-button]'
  }
};

function detectEcommerceSite() {
  const url = window.location.href;

  for (let [site, config] of Object.entries(ECOMMERCE_PATTERNS)) {
    if (config.urlPattern.test(url) && config.productPattern.test(url)) {
      return {
        site,
        isProductPage: true,
        specificSelector: config.cartButton
      };
    }
  }

  return null;
}
```

**Advantages:**
- ✅ Handles sites without proper Schema.org markup
- ✅ Site-specific optimizations for major platforms
- ✅ Fallback when Schema.org detection fails

---

### 3. Do We Need a Whitelist?

**Answer: No, but optional enhancement for reliability**

#### **Recommended Approach: Automatic Detection + Optional Whitelist**

**Primary (No whitelist):**
1. Schema.org structured data detection (works on 45M+ sites)
2. Button selector heuristics (broad compatibility)
3. User can manually activate intervention anytime

**Enhanced (Optional whitelist):**
- Pre-configured selectors for top 100 e-commerce sites
- Faster, more reliable detection
- Better handling of single-page apps (SPAs) like modern Amazon

#### **Hybrid Strategy:**
```javascript
// Detection priority order:
async function detectShoppingContext() {
  // 1. Try Schema.org (most reliable)
  const productData = detectProductPage();
  if (productData.isProduct) {
    return { method: 'schema', data: productData };
  }

  // 2. Try known site patterns (faster for popular sites)
  const knownSite = detectEcommerceSite();
  if (knownSite) {
    return { method: 'whitelist', data: knownSite };
  }

  // 3. Fall back to heuristics (broadest coverage)
  const buttons = findAddToCartButtons();
  if (buttons.length > 0) {
    return { method: 'heuristic', buttons };
  }

  // 4. No shopping detected
  return { method: 'none' };
}
```

---

### 4. Implementation Architecture

#### **Chrome Extension Structure**

```
purchase-pause/
├── manifest.json (Manifest V3)
├── public/
│   ├── background.js (Service worker)
│   └── icons/
├── src/
│   ├── content/
│   │   ├── contentScript.ts (Injected into shopping pages)
│   │   ├── overlay.tsx (Modal intervention UI)
│   │   └── detectionEngine.ts (Schema.org + button detection)
│   ├── sidepanel/
│   │   ├── SidePanel.tsx (Main persistent UI)
│   │   ├── Dashboard.tsx (Spending tracker)
│   │   └── Settings.tsx (Configuration)
│   └── shared/
│       ├── interventionLibrary.ts
│       └── storage.ts
```

#### **Manifest V3 Configuration**

```json
{
  "manifest_version": 3,
  "name": "Purchase Pause",
  "version": "1.0.0",

  "permissions": [
    "storage",
    "sidePanel"
  ],

  "host_permissions": [
    "*://*/*"  // Needed to detect shopping on any site
  ],

  "background": {
    "service_worker": "background.js"
  },

  "side_panel": {
    "default_path": "sidepanel.html"
  },

  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content/contentScript.js"],
      "run_at": "document_idle",
      "all_frames": false
    }
  ],

  "action": {
    "default_title": "Purchase Pause"
  }
}
```

#### **Content Script Flow**

```javascript
// contentScript.ts - Main detection and interception

// 1. Page load detection
window.addEventListener('load', () => {
  detectAndMonitorShopping();
});

// 2. Continuous monitoring for SPAs
const observer = new MutationObserver(() => {
  detectAndMonitorShopping();
});
observer.observe(document.body, { childList: true, subtree: true });

// 3. Detection function
async function detectAndMonitorShopping() {
  const context = await detectShoppingContext();

  if (context.method !== 'none') {
    // Attach click interceptors to cart buttons
    attachInterceptors(context);

    // Show subtle indicator that Purchase Pause is active
    showActiveIndicator();
  }
}

// 4. Click interception
function attachInterceptors(context) {
  const buttons = getCartButtons(context);

  buttons.forEach(button => {
    button.addEventListener('click', async (e) => {
      // Get user settings
      const settings = await chrome.storage.sync.get(['enabled', 'autoIntervene']);

      if (settings.enabled && settings.autoIntervene) {
        e.preventDefault();
        e.stopPropagation();

        // Show intervention overlay
        showInterventionOverlay({
          productName: context.data.name,
          price: context.data.price,
          originalEvent: e,
          originalButton: button
        });
      }
    }, true); // Capture phase to intercept before site handlers
  });
}

// 5. Intervention overlay
function showInterventionOverlay(data) {
  // Inject React overlay component
  const overlay = document.createElement('div');
  overlay.id = 'purchase-pause-overlay';
  document.body.appendChild(overlay);

  // Render intervention UI (React component)
  ReactDOM.render(
    <InterventionOverlay {...data} />,
    overlay
  );
}
```

---

### 5. Real-World Example: Amazon

**How it would work on Amazon.com:**

#### **Detection:**
```javascript
// Amazon product page: https://www.amazon.com/dp/B08N5WRWNW

// Step 1: Schema.org detection
const jsonLd = document.querySelector('script[type="application/ld+json"]');
// Amazon includes: { "@type": "Product", "name": "...", "offers": {...} }
// ✅ DETECTED as product page

// Step 2: Button detection
// Amazon button: <input id="add-to-cart-button" name="submit.add-to-cart">
const cartButton = document.getElementById('add-to-cart-button');
// ✅ BUTTON FOUND

// Step 3: Extract product data
const productData = {
  name: jsonLd.name, // "Wireless Headphones"
  price: jsonLd.offers.price, // "199.99"
  currency: jsonLd.offers.priceCurrency // "USD"
};
```

#### **Intervention:**
```
User clicks "Add to Cart" on Amazon
↓
Content script intercepts click
↓
Semi-transparent overlay appears OVER Amazon page
↓
Shows product: "Wireless Headphones - $199.99"
↓
Intervention options:
  - 15-minute pause
  - Cognitive challenge
  - Financial impact
  - Continue to cart
↓
User completes intervention
↓
If approved: Original click is allowed through
If declined: Click is cancelled, overlay closes
↓
Side panel updates with decision logged
```

---

### 6. Privacy & Permissions

**Required Permissions:**
- `storage`: Save user preferences and spending data locally
- `sidePanel`: Display persistent side panel UI
- `host_permissions: "*://*/*"`: Detect shopping on any website

**Privacy Promise:**
- ✅ All data stored locally (chrome.storage.local)
- ✅ No data sent to external servers
- ✅ No purchase history uploaded
- ✅ Optional: Anonymous usage statistics (opt-in only)

---

### 7. User Settings & Controls

**Configuration Options:**

```javascript
const defaultSettings = {
  // Core functionality
  enabled: true,
  autoIntervene: true, // Auto-show overlay on cart clicks

  // Intervention preferences
  defaultIntervention: '15-minute-pause', // or 'cognitive-challenge', 'financial-impact'
  delayDuration: 15, // minutes (5-60)

  // Site management
  whitelistedSites: [], // Sites to never intervene (e.g., grocery delivery)
  blacklistedSites: [], // Sites to always intervene

  // Financial tracking
  monthlyBudget: 200, // Impulse spending budget
  trackingEnabled: true,

  // UI preferences
  showIndicator: true, // Show subtle "PP" badge when active on page
  overlayPosition: 'center', // or 'sidebar'
};
```

---

## Recommended Implementation Phases

### Phase 1: Core Detection + Side Panel
1. Build Schema.org detection engine
2. Create side panel UI with manual intervention trigger
3. Basic spending tracker
4. Test on 20+ major e-commerce sites

### Phase 2: Auto-Intervention
1. Add content script button detection
2. Implement click interception
3. Build overlay intervention UI
4. Add 15-minute timer + cognitive challenges

### Phase 3: Optimization
1. Add site-specific whitelist for top 50 sites
2. Improve SPA detection (React/Vue site handling)
3. Add financial impact calculations
4. Build achievement system

### Phase 4: Mobile (Android)
1. Port to React Native
2. Mobile browser detection
3. Mobile app detection (Amazon app, etc.)

---

## Key Takeaways

✅ **Side Panel + Overlay Hybrid** - Best UX based on Chrome recommendations
✅ **Schema.org Primary Detection** - Works on 45M+ sites without whitelist
✅ **Button Heuristics Fallback** - Broad compatibility across platforms
✅ **Optional Whitelist** - Enhanced reliability for popular sites
✅ **No Standard API** - E-commerce buttons vary, but patterns are detectable
✅ **Privacy-First** - All data local, minimal permissions needed

The architecture mirrors Crisis Helper's proven design while adapting to the unique challenges of e-commerce detection.
