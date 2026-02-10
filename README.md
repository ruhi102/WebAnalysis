# Wickes E-Commerce Platform Analysis

## Overview

This document provides a comprehensive technical analysis of the Wickes e-commerce website architecture, focusing on rendering strategies, API interactions, and the implementation of "Add to Basket" functionality. The analysis was conducted through browser DevTools network inspection and includes a working prototype demonstrating how Product Listing Page (PLP) add-to-basket functionality could be implemented.

---

## Table of Contents

1. [Product Detail Page (PDP) Architecture](#product-detail-page-pdp-architecture)
2. [Rendering Strategy: Hybrid Approach](#rendering-strategy-hybrid-approach)
3. [Add to Basket API Analysis](#add-to-basket-api-analysis)
4. [Shopping Cart Retrieval](#shopping-cart-retrieval)
5. [CSRF Token & Session Management](#csrf-token--session-management)
6. [Product Listing Page Limitations](#product-listing-page-limitations)
7. [Prototype Implementation](#prototype-implementation)
8. [Key Findings & Recommendations](#key-findings--recommendations)

---

## Product Detail Page (PDP) Architecture

### Initial Page Load

When navigating to a Product Detail Page, the browser makes a primary request to load the page:

**URL Pattern:**
```
https://www.wickes.co.uk/{PRODUCT_TITLE}/p/{PRODUCT_ID}
```

**Example:**
```
https://www.wickes.co.uk/Dulux-Matt-Emulsion-Paint---Pure-Brilliant-White---10L/p/113669
```

### Server-Side Rendering (SSR)

The initial request is handled server-side:

1. **Client Request**: Browser sends GET request to the product URL
2. **Server Processing**: Server fetches all product data from backend systems
3. **HTML Generation**: Server renders complete HTML page with product information
4. **Response**: Returns fully-formed HTML document containing:
   - Product details (name, SKU, description)
   - Images
   - Pricing information
   - Product specifications
   - Initial page structure

**What's NOT included in initial SSR:**
- Product reviews/ratings
- Personalized recommendations
- Some dynamic third-party content


## Rendering Strategy: Hybrid Approach

Wickes employs a **hybrid rendering strategy** that combines Server-Side Rendering (SSR) with Client-Side Rendering (CSR) for optimal performance and user experience.

### Phase 1: Server-Side Rendering (SSR)

**Purpose**: Fast initial page load with core content

**Rendered Content**:
- Product information (name, SKU, description)
- Product images
- Pricing
- Product specifications
- Static page structure

### Phase 2: Client-Side Processing

After the HTML loads, the browser executes JavaScript to enhance the page:

**Scripts Loaded**:
- jQuery
- Custom site scripts (min.js)
- Consent management (otSDKStub.js)
- Analytics and tracking scripts
- Third-party integration scripts

**Third-Party Resources**:
- Product images from CDN
- Fonts and styling assets
- Analytics beacons

### Phase 3: Dynamic Content Injection (CSR)

**PowerReviews Integration**:
```
API Call: PowerReviews service
Purpose: Fetch and display product reviews/ratings
Method: Client-side JavaScript fetch
```

The ratings component is rendered separately via PowerReviews API, allowing for:
- Real-time review updates
- User-generated content without page reload
- Third-party rating system integration

**Other Dynamic Components**:
- Product recommendations

### Architectural Benefits

1. **Fast Time-to-Interactive**: Core content visible immediately (SSR)
2. **Dynamic Updates**: Reviews and recommendations load without blocking
3. **SEO Optimization**: Search engines can crawl SSR content
4. **Personalization**: Client-side rendering enables user-specific content
5. **Third-Party Integration**: Modular loading of external services

---

## What are the Components Rendered Differently from Server Response?

### Here is what's Included in Initial Server Response (SSR)

When the server returns the HTML page, it includes:

✅ **Product Core Information**
- Product name
- SKU (Product Code)
- Product description
- Product images
- Pricing information (offer price, original price)
- Product specifications
- Stock availability indicator
- Add to Basket form (including CSRF token)
- Delivery/Collection options
- Product categories and breadcrumbs

✅ **Page Structure**
- Header and navigation
- Footer
- Page layout and styling
- Form elements for adding to cart

### What's NOT Included in Initial Server Response

These components are loaded separately via client-side JavaScript after the page loads:

❌ **Product Reviews & Ratings** (PowerReviews Integration)

**How it's rendered:**
```
1. Initial HTML loads with placeholder or loading state
2. JavaScript executes after page load
3. API call to PowerReviews service
4. Reviews injected into DOM dynamically
```

**API Details:**
- **Service**: PowerReviews (Third-party review platform)
- **Method**: Client-side fetch/XHR


❌ **Personalized Product Recommendations**

**How it's rendered:**
- Loaded via client-side scripts (Taggstar or similar)
- Based on user browsing history
- Cookie/session-based personalization
- Injected after main content loads


❌ **Third-Party Integrations**

**Examples:**
- Analytics tracking (Google Analytics, etc.)

### Technical Evidence from DevTools

**Initial HTML Response**
![PDP Response](https://i.ibb.co/zWGX9gBR/reviews-not-rendered-in-pdp-call.png)

**PowerReviews Call**
![PowerReviews ](https://i.ibb.co/vbfZTpv/For-Rendering-power-reviews.png)


### Developer Tools Investigation Process

To verify this hybrid rendering approach, I followed these steps:

1. **Navigate to PDP**: `https://www.wickes.co.uk/Dulux-Matt-Emulsion-Paint---Pure-Brilliant-White---10L/p/113669`

2. **Open DevTools** (F12 or Right Click → Inspect)

3. **Network Tab Configuration**:
   - ✅ Disable cache (to see all requests)
   - ✅ Preserve log (keep history)

4. **Refresh Page** (Ctrl+R) to capture initial load

5. **Analyze Network Requests**:
   - First request: HTML document (contains SSR content)
   - Subsequent requests: JavaScript files, CSS, images
   - Later requests: PowerReviews API

6. **Examine HTML Response**:
   - Click on the main HTML request
   - View "Response" tab
   - Search for review content → Not found (placeholder only)

7. **Examine PowerReviews Request**:
   - Find PowerReviews API call in Network tab
   - View "Response" tab
   - See JSON with review data

8. **DOM Inspection**:
   - Elements tab in DevTools
   - Locate `#pr-reviewdisplay` element
   - Observe it's empty in initial HTML
   - Watch it populate after JavaScript execution

---

## Add to Basket API Analysis

### API Endpoint

![API_ENDPOINT_ADD](https://i.ibb.co/hF7Kjg02/Add-Cart.png)
```
POST https://www.wickes.co.uk/cart/add
```

### Request Method

- **Type**: POST 
- **Content-Type**: `application/x-www-form-urlencoded; charset=UTF-8`
- **Purpose**: Adds specified product with quantity to user's shopping cart

### Request Headers

```http
POST /cart/add HTTP/1.1
Host: www.wickes.co.uk
Accept: */*
Accept-Language: en-US,en;q=0.9
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: https://www.wickes.co.uk
Referer: https://www.wickes.co.uk/Dulux-Matt-Emulsion-Paint---Pure-Brilliant-White---10L/p/113669
X-Requested-With: XMLHttpRequest
Cookie: [session cookies]
```

### Request Payload

The payload is URL-encoded form data with the following fields:

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `productCodePost` | String | Yes | Product SKU/Code | `113669` |
| `qty` | Integer | Yes | Quantity to add | `1` |
| `addedForDelivery` | Boolean | Yes | Delivery vs. collection flag | `true` |
| `postcode` | String | No | Optional postcode for delivery | `""` (empty) |
| `CSRFToken` | String | Yes | CSRF protection token | `be1ea887-ae58-43b8-bf82-391ac31f3b7e` |

### Example Request Body

```
productCodePost=113669&qty=1&addedForDelivery=true&postcode=&CSRFToken=be1ea887-ae58-43b8-bf82-391ac31f3b7e
```

### Complete cURL Example

```bash
curl -X POST 'https://www.wickes.co.uk/cart/add' \
  --header 'Content-Type: application/x-www-form-urlencoded; charset=UTF-8' \
  --header 'X-Requested-With: XMLHttpRequest' \
  --header 'Cookie: JSESSIONID=Y12-...; wickes-cart=...' \
  --data-urlencode 'productCodePost=113669' \
  --data-urlencode 'qty=1' \
  --data-urlencode 'addedForDelivery=true' \
  --data-urlencode 'postcode=' \
  --data-urlencode 'CSRFToken=be1ea887-ae58-43b8-bf82-391ac31f3b7e'
```
### Sample Response 

```json

{
  "event": "checkout",
  "orderType": "DELIVERY",
  "checkoutStep": 1,
  "product": {
    "name": "Dulux Matt Emulsion Paint - Egyptian Cotton - 5L",
    "id": "106944",
    "price": "28",
    "quantity": 1
  },
  "cartTotal": 32.0,
  "cartItems": [
    {
      "name": "Dulux Matt Emulsion Paint - Egyptian Cotton - 5L",
      "sku": "106944",
      "quantity": 1,
      "price": 28.0
    }
  ],
  "message": "You've just added Dulux Matt Emulsion Paint - Egyptian Cotton - 5L to your basket",
  "status": "success"
}

```

---

## Shopping Cart Retrieval

### API Endpoint

![API_ENDPOINT](https://i.ibb.co/8npwmdGz/Get-Cart.png)

```
GET https://www.wickes.co.uk/checkout-rs/user/cart
```

### Request Method
- **Type**: GET
- **Purpose**: Retrieves current state of user's shopping cart
- **Authentication**: Session-based (via cookies)

### Required Headers

```http
GET /checkout-rs/user/cart HTTP/1.1
Host: www.wickes.co.uk
Cookie: JSESSIONID=Y16-...; wickes-cart=61015fd7-eec5-4059-945a-8f893d2d9c2a
```

### Example Request

```bash
curl 'https://www.wickes.co.uk/checkout-rs/user/cart' \
  --header 'Cookie: JSESSIONID=Y16-6babcbf9-3a6e-4a7f-8119-bebfbbb453c5; wickes-cart=61015fd7-eec5-4059-945a-8f893d2d9c2a'
```

### Cart Response Structure

The endpoint returns a JSON object containing:

```json
{
  "orderCode": "690913014",
  "subTotal": "£28.00",
  "totalTax": "£5.33",
  "deliveryCost": "£4.00",
  "totalDiscounts": "£0.00",
  "totalPrice": "£32.00",
  "items": [
    {
      "productName": "Dulux Matt Emulsion Paint - Egyptian Cotton - 5L",
      "productCode": "106944",
      "price": "£28.00",
      "quantity": 1,
      "category": "Painting & Decorating/Interior Paint/Dulux",
      "imageUrl": "//media.wickes.co.uk/is/image/wickes/I9026_106944_00?$normal$",
      "totalPrice": "£28.00"
    }
  ],
  "paymentMethods": {
    "payPalEnabled": true
  },
  "deliveryMethod": "DELIVERY",
  "orderFulfilment": {
    "availableForDelivery": true,
    "availableForCollection": true
  },
  "totalItems": 1
}
```

## CSRF Token & Session Management

### What is CSRF Protection?

**Cross-Site Request Forgery (CSRF)** protection prevents unauthorized commands from being transmitted from a user that the web application trusts. Wickes implements CSRF tokens to secure state-changing operations.

### CSRF Token Implementation

**Location on PDP**:
- Embedded in rendered HTML as hidden form input
![CSRF_INPUT](https://i.ibb.co/r20qvHgn/CSRF-Token-Hidden.png)
- Generated server-side during page rendering
- Unique per session (and potentially per page load)



### Current Limitations

**PLP Challenge**: CSRF tokens are NOT readily available on Product Listing Pages because:
- Product Listing page doesn't have add-to-cart forms by default
- Tokens are generated as part of PDP form rendering


### Prototype Implementation Challenge

**Current Approach** (Demo Only):
```javascript
// ⚠️ HARDCODED TOKEN - NOT PRODUCTION SAFE
const token = "a86d7016-8e0f-4740-8e00-8f6cf3c6efff";
```

**Why This Works** (temporarily):
- Token extracted from active browser session
- Valid for duration of that session
- Proves concept of API contract

**Why This Fails** (in production):
- Token changes per session
- Token may rotate periodically
- Other users have different tokens
- Token may expire

### Production-Ready Solutions

#### Option 1: Meta Tag Injection (Server-Side)

Server renders token in page header:
```html
<meta name="csrf-token" content="be1ea887-ae58-43b8-bf82-391ac31f3b7e">
```

JavaScript retrieves token:
```javascript
const token = document.querySelector('meta[name="csrf-token"]').content;
```

#### Option 2: API Token Endpoint

Create dedicated endpoint to fetch token:
```javascript
const response = await fetch('/api/csrf-token');
const { token } = await response.json();
```

#### Option 3: Pre-fetch from PDP

Before adding from PLP, fetch PDP HTML and extract token:
```javascript
async function getCSRFToken(productCode) {
  const response = await fetch(`/p/${productCode}`);
  const html = await response.text();
  const parser = new DOMParser();
  const doc = parser.parseFromString(html, 'text/html');
  return doc.querySelector('input[name="CSRFToken"]').value;
}
```

**Trade-offs**:
- ✅ Most reliable
- ❌ Additional network request
- ❌ Slower user experience

---

## Product Listing Page Limitations

### Current UX Flow

**Standard E-Commerce Pattern**: Add to cart directly from product listing , just like Amazon 

## Prototype Implementation

### Overview

To demonstrate feasibility of PLP add-to-cart, I created a UserScript that:

1. Scans product cards on PLP
2. Injects add-to-basket forms dynamically
3. Handles form submission via AJAX
4. Mimics PDP API contract exactly

[![Demo Video](https://i.ibb.co/Fbfn9t9X/unnamed.jpg)](https://youtu.be/u4Dfa2lpcWQ)


### Complete UserScript Code

```javascript
// ==UserScript==
// @name         Wickes Hardcoded Add To Basket
// @match        https://www.wickes.co.uk/*
// @run-at       document-end
// ==/UserScript==

(function () {
  "use strict";

  /**
   * Injects add-to-cart forms into product cards on PLP
   */
  function injectForm() {
    // Find all product cards with data-product-code attribute
    document.querySelectorAll("[data-product-code]").forEach(card => {
      // Skip if already injected
      if (card.dataset.formInjected) return;

      // Create form element
      const form = document.createElement("form");
      form.className = "add-to-cart-form";
      form.action = "https://www.wickes.co.uk/cart/add";
      form.method = "post";

      // Inject form fields matching PDP contract
      form.innerHTML = `
        <input type="hidden" name="productCodePost" value="106974" />
        <input type="hidden" name="postcode" value="" />
        <input type="hidden" name="CSRFToken" value="a86d7016-8e0f-4740-8e00-8f6cf3c6efff" />
        <input type="hidden" name="addedForDelivery" value="true" />
        <input type="hidden" name="qty" value="1" />

        <button type="submit" class="add-to-basket-btn">
          Add to Basket
        </button>
      `;

      // Intercept form submission to prevent page reload
      form.addEventListener("submit", async (e) => {
        e.preventDefault(); // 🚫 Stop default form submission

        const btn = form.querySelector(".add-to-basket-btn");
        btn.disabled = true;
        btn.textContent = "Adding…";

        // Serialize form data to URL-encoded format
        const body = new URLSearchParams(new FormData(form)).toString();

        try {
          // Send AJAX request matching PDP behavior
          const res = await fetch("/cart/add", {
            method: "POST",
            headers: {
              "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
              "X-Requested-With": "XMLHttpRequest",
              "Accept": "*/*"
            },
            body,
            credentials: "same-origin" // Include session cookies
          });

          if (!res.ok) throw new Error("Add failed");

          // Success feedback
          btn.textContent = "Added ✓";
          console.log("Added to basket (hardcoded)");

          // Optional: Refresh cart count in header
          // await refreshCartDisplay();

        } catch (err) {
          // Error handling
          console.error(err);
          btn.textContent = "Add to Basket";
          btn.disabled = false;
        }
      });

      // Append form to product card
      card.appendChild(form);
      card.dataset.formInjected = "true";
    });
  }

  // Watch for dynamic content (infinite scroll, filters)
  const observer = new MutationObserver(injectForm);
  observer.observe(document.body, { childList: true, subtree: true });

  // Initial injection on page load
  injectForm();
})();
```

### How It Works

#### 1. Product Card Detection

```javascript
document.querySelectorAll("[data-product-code]")
```

- Scans DOM for elements with `data-product-code` attribute
- Each product card on PLP has this attribute with SKU value
- Allows targeting specific product containers

#### 2. Form Injection

```javascript
const form = document.createElement("form");
form.innerHTML = `<input type="hidden" name="productCodePost" value="106974" />...`;
card.appendChild(form);
```

**Key Points**:
- Creates HTML form element programmatically
- Mirrors exact PDP form structure
- Hidden inputs contain all required fields
- Visible submit button for user interaction

**Why Form Elements?**
- Leverages browser's native form serialization
- Easy data collection via `FormData` API
- Semantic HTML structure
- Could fall back to traditional POST if JavaScript fails

#### 3. AJAX Submission

```javascript
e.preventDefault(); // Stop normal form submission
const body = new URLSearchParams(new FormData(form)).toString();
await fetch("/cart/add", { method: "POST", body, ... });
```

**Benefits**:
- No page reload (seamless UX)
- Maintains user's position on PLP
- Allows instant feedback
- Can update cart count without navigation

#### 4. Dynamic Content Handling

```javascript
const observer = new MutationObserver(injectForm);
observer.observe(document.body, { childList: true, subtree: true });
```

**Purpose**:
- Handles infinite scroll product loading
- Re-injects forms when filters applied
- Catches dynamically added products
- Ensures all products get forms

### Limitations & Warnings

⚠️ **This is a proof-of-concept only**

**Critical Issues**:

1. **Hardcoded CSRF Token**
   ```javascript
   value="a86d7016-8e0f-4740-8e00-8f6cf3c6efff" // ❌ INVALID for other users
   ```
   - Token from my specific session
   - Won't work for other users
   - Will expire when session ends


### Production Implementation Requirements

To make this production-ready:

1. **Dynamic CSRF Token Retrieval**
   ```javascript
   const token = await fetchCSRFToken(); // From server API
   ```

---

## Key Findings & Recommendations

### Technical Findings

#### 1. Differential Rendering: What's Server-Side vs Client-Side

**CRITICAL FINDING**: The PDP uses a split rendering strategy where core product data is server-rendered but reviews/recommendations are client-rendered.

**Server-Side Rendered (SSR) - Available Immediately:**
- ✅ Product name, SKU, description
- ✅ Product images
- ✅ Pricing (offer price, original price)
- ✅ Add to Basket form with CSRF token
- ✅ Delivery/Collection options
- ✅ Product specifications
- ✅ Page structure and navigation

**Client-Side Rendered (CSR) - Loaded After Page Load:**
- ❌ **Product Reviews** (PowerReviews API )
- ❌ **Star Ratings** (PowerReviews API )
- ❌ **Product Recommendations** 

**Why This Matters:**
- Users can start interacting with core features (Add to Cart) immediately
- Reviews don't block critical functionality
- SEO benefits from SSR product data
- Fresh user-generated content without cache invalidation

**Evidence:** Network analysis shows HTML response contains product data but empty `<div id="pr-reviewdisplay">` placeholder that gets populated via subsequent PowerReviews API call.

#### 2. Hybrid Rendering Architecture

**Finding**: Wickes uses a sophisticated hybrid rendering approach
- ✅ Core content served via SSR for fast initial load
- ✅ Dynamic elements (reviews, recommendations) loaded client-side
- ✅ Good separation of concerns between static and dynamic content

**Recommendation**: This is a solid architectural pattern. Consider documenting it clearly for development teams to maintain consistency.

#### 2. CSRF Token Management

**Finding**: CSRF tokens are PDP-specific and not available on PLP
- ❌ Blocks implementation of PLP add-to-cart without architectural changes
- ⚠️ Security-first approach (good) but impacts UX

**Recommendation**: Implement one of these solutions:

**Option A** (Recommended): Server-side token injection
```html
<!-- In PLP header -->
<meta name="csrf-token" content="{{ csrfToken }}">
```

**Option B**: Dedicated token API endpoint
```javascript
GET /api/csrf-token → { token: "..." }
```

**Option C**: Progressive enhancement
- Default: Navigate to PDP (current behavior)
- Enhanced: Fetch token + add from PLP (if JavaScript available)

#### 3. API Contract Analysis

**Finding**: Clear, consistent API contract for cart operations
- ✅ Well-structured form-encoded POST request
- ✅ RESTful cart retrieval endpoint
- ✅ Proper use of session cookies


#### 4. PLP Add-to-Cart Gap

**Finding**: Competitors (Screwfix, B&Q) offer PLP list add-to-cart feature
- ❌ Wickes requires PDP navigation for every add
- ⚠️ Creates friction in multi-item shopping scenarios

## Appendix

### Glossary

**CSR (Client-Side Rendering)**: Rendering content in the browser using JavaScript

**CSRF (Cross-Site Request Forgery)**: Security vulnerability where unauthorized commands are transmitted from a trusted user

**PDP (Product Detail Page)**: Individual product page with full details

**PLP (Product Listing Page)**: Category or search results page showing multiple products

**SSR (Server-Side Rendering)**: Rendering HTML on the server before sending to browser

**XHR (XMLHttpRequest)**: Browser API for making HTTP requests from JavaScript

### Tools Used

**Browser DevTools**:
- Network tab for request inspection
- Console for JavaScript debugging
- Elements tab for DOM analysis

**Testing Tools**:
- Postman for API testing
- cURL for command-line requests
- UserScript managers (Tampermonkey/Greasemonkey)

### Related Documentation

- [PowerReviews API Documentation](https://www.powerreviews.com/developers)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

---

## License

This analysis is for educational and research purposes only. All code examples are provided as-is without warranty. Wickes™ and related trademarks are property of their respective owners.

**Author**: Ruhi Rownak
**Date**: February 10, 2026  
**Version**: 1.0
