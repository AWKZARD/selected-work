# Geolocation-Enabled E-Commerce Ordering Platform

## Architecture Case Study

> **Scope and sanitization:** This document describes a storefront ordering architecture without exposing the storefront’s identity, customer data, private catalog configuration, or production endpoints.

- **Project context:** Specialty-food storefront implementation
- **Role:** Design and implementation of the browser application and ordering workflow
- **Source availability:** Private/sanitized for this case study
- **Deployment model:** Static hosting with no custom application server
- **Managed services:** Netlify hosting and Netlify Forms
- **Verification status:** Manual browser and viewport testing; automated tests are not yet implemented

## 1. Problem and Goal

The storefront needed a mobile-first ordering workflow that could handle customizable products, delivery-zone fees, pickup orders, and imprecise street-address information without requiring a custom backend deployment.

The main requirements were:

- Represent products with paid add-ons and free-text customization without incorrectly merging distinct cart lines.
- Capture device GPS coordinates when available, with manual landmark entry as a fallback.
- Apply different validation and fee behavior to **Delivery** and **Store Pickup**.
- Prepare a structured order for a messaging-based fulfillment workflow.
- Submit an order-initiation record to a managed form endpoint without delaying the messaging handoff.
- Handle permission errors, unavailable location services, popup restrictions, and telemetry failures gracefully.

The application has **no custom application backend**, but it is not backend-free: Netlify Forms is a managed backend service, and fulfillment depends on an external messaging channel.

## 2. Technology Overview

- **Application:** HTML5, CSS3, and vanilla JavaScript ES6+ modules
- **Layout:** Bootstrap 5, Flexbox, Grid, CSS custom properties, `clamp()`, dynamic viewport units, and safe-area insets
- **Browser APIs:**
  - Geolocation API
  - Web Storage API
  - DOM `CustomEvent`
  - Fetch API
- **Hosting:** Netlify static hosting
- **Order-initiation logging:** Netlify Forms with a honeypot field
- **Build model:** Zero-build static deployment; no production bundler, package manager, or Node.js server required

## 3. High-Level Architecture

```text
 +----------------------+  +----------------------+  +----------------------+
 | Product detail view  |  | Shopping cart view   |  | Checkout interface   |
 | - add-ons            |  | - quantities         |  | - delivery/pickup    |
 | - custom notes       |  | - line selection     |  | - zone and GPS       |
 +----------+-----------+  +----------+-----------+  +----------+-----------+
            |                        |                         |
            v                        v                         v
 +----------------------+  +----------------------+  +----------------------+
 | Cart state module    |  | Pricing module       |  | Location and fee     |
 | - composite identity |  | - item totals        |  | state handling       |
 | - localStorage       |  | - zone fee display   |  | - GPS/manual fallback|
 +----------+-----------+  +----------+-----------+  +----------+-----------+
            |                        |                         |
            +------------------------+-------------------------+
                                     |
                       deliveryFeeChanged CustomEvent
                                     |
                                     v
                  +---------------------------------------+
                  | Checkout validation and orchestration |
                  | - non-empty cart                      |
                  | - phone validation                    |
                  | - conditional address validation      |
                  | - order-reference generation          |
                  +------------------+--------------------+
                                     |
                    +----------------+----------------+
                    |                                 |
                    v                                 v
      +----------------------------+     +----------------------------+
      | Messaging handoff          |     | Managed form submission    |
      | - prepared order payload   |     | - order-initiation record  |
      | - user-gesture window.open |     | - asynchronous fetch       |
      | - reopen fallback          |     | - best-effort result       |
      +----------------------------+     +----------------------------+
```

The two submission paths are not transactional. The messaging application may require the user to confirm and send the prepared message, while the form request may succeed or fail independently.

## 4. Key Engineering Decisions

### 4.1 Customization-Aware Cart Identity

**Decision:** Identify the logical configuration of a cart line using more than its base product ID. The comparison signature incorporates normalized add-on IDs and customization text, while a separate cart-line identifier supports UI operations.

This prevents products with the same base SKU but different add-ons or notes from being treated as interchangeable merely because they share a product ID or price.

**Trade-off:** Normalization and serialization are more involved than a simple `{ productId: quantity }` map. The application must also define whether equivalent configurations should merge or remain separate lines.

### 4.2 Decoupled Fee Synchronization

**Decision:** When checkout changes between Delivery and Pickup, it emits a `deliveryFeeChanged` browser event consumed by the cart summary.

This avoids circular imports between the checkout and cart modules and does not require a larger state-management dependency.

**Trade-off:** Event-based communication makes the payload contract less visible than a direct typed function interface. The event name, payload shape, and listener lifecycle require consistent documentation and regression testing.

### 4.3 Messaging Handoff and Best-Effort Logging

**Decision:** Invoke `window.open` directly from the user’s submit gesture and send the managed form request asynchronously.

Starting the handoff directly in the gesture call stack reduces the likelihood of popup blocking. A visible reopen link provides a fallback if the external application does not open.

The logging request is intentionally non-blocking. A logging failure should not prevent the user from continuing the messaging workflow.

**Consistency limitation:** These operations do not form a confirmed-order transaction:

- Logging may succeed even if the user never sends the message.
- The user may send the message while logging fails.
- A prepared messaging payload does not prove fulfillment or even message delivery.

The form record should therefore be interpreted as **order initiation**, not confirmed fulfillment.

### 4.4 Geolocation State Handling

**Decision:** Model location acquisition as explicit UI states:

```text
Idle -> Locating -> Attached
                 -> Retry / Manual fallback
```

The implementation requests high-accuracy coordinates with a bounded timeout and rejects cached positions through `maximumAge: 0`. Permission denial, timeout, and unavailable-location errors produce actionable feedback.

Manual landmark entry keeps checkout available when GPS fails or the user declines permission.

**Trade-off:** High-accuracy location requests can be slower and consume more power. A timeout prevents an indefinite spinner but does not guarantee that coordinates will be obtained within that period on every browser or device.

## 5. Validation and Verification

### Browser-Side Validation

The checkout flow includes:

- Cart-selection and non-empty checks
- Phone-number normalization and regional format validation
- Delivery-address validation only when the order type is Delivery
- Pickup handling that does not require delivery-only fields
- Currency parsing, rounding, and display formatting
- Conditional fee updates when the fulfillment method changes

These checks improve user experience, but they are not an authoritative security boundary. Browser JavaScript, submitted form fields, prices, and `localStorage` can all be modified by the user.

Operational fulfillment must therefore treat submitted values as untrusted and confirm product availability, pricing, delivery zone, and final order details.

### Current Verification

Verification currently consists of manual browser and viewport testing. There is no automated unit-test or browser end-to-end suite at the time of writing.

Important regression scenarios include:

- Same base SKU with different customizations
- Delivery-to-Pickup fee reset
- Pickup without a delivery address
- Delivery with missing zone or address information
- Geolocation permission denial, timeout, and unsupported-browser behavior
- Popup-blocked messaging handoff
- Managed form submission failure
- Invalid or non-finite pricing input

## 6. Reliability, Privacy, and Operational Limitations

- **Connectivity:** Persisting cart state locally does not make messaging or form submission available offline.
- **Order consistency:** Messaging handoff and form logging are independent, best-effort operations.
- **No authoritative backend:** The static client does not provide server-side pricing, inventory reservation, payment verification, or a confirmed-order ledger.
- **Spam protection:** A honeypot can reduce basic automated submissions but is not authentication or comprehensive abuse prevention.
- **Personal data:** Phone numbers, addresses, and GPS coordinates are sensitive. Collection, transmission, retention, and deletion should follow the storefront’s actual operational and privacy requirements.
- **Storage:** Only necessary state should be persisted in `localStorage`; sensitive checkout data should not be retained unnecessarily.

This case study does not claim payment processing, inventory reservation, guaranteed message delivery, or confirmed fulfillment.

## 7. Sanitized Code Illustration

The following example demonstrates unambiguous configuration signatures and explicit numeric validation. It is standalone illustrative code, not the complete storefront implementation.

```javascript
function normalizeRequiredId(value, label) {
    const normalized = String(value ?? "").trim();

    if (!normalized) {
        throw new TypeError(`${label} must not be empty.`);
    }

    return normalized;
}

/**
 * Build an unambiguous signature for equivalent line-item configurations.
 * JSON encoding avoids delimiter collisions between IDs and custom notes.
 */
export function buildLineItemSignature(skuId, addOns = [], customNote = "") {
    const normalizedSku = normalizeRequiredId(skuId, "SKU ID");

    const normalizedAddOnIds = addOns
        .map((item) => normalizeRequiredId(item?.id, "Add-on ID"))
        .sort();

    const normalizedNote = String(customNote ?? "")
        .trim()
        .toLowerCase();

    return JSON.stringify([
        normalizedSku,
        normalizedAddOnIds,
        normalizedNote,
    ]);
}

/**
 * Validate an amount supplied as a number and return whole currency units.
 * String-to-number parsing belongs in the input-validation layer.
 */
function checkedWholeUnits(value, label) {
    if (
        typeof value !== "number" ||
        !Number.isFinite(value) ||
        value < 0
    ) {
        throw new TypeError(
            `${label} must be a finite, non-negative number.`
        );
    }

    return Math.round(value);
}

/**
 * Calculate a display-price candidate from validated numeric inputs.
 * Fulfillment staff or an authoritative backend must still confirm pricing.
 */
export function computeUnitPrice(basePrice, addOns = []) {
    const base = checkedWholeUnits(basePrice, "Base price");

    return addOns.reduce((total, item, index) => {
        const fee = checkedWholeUnits(
            item?.price,
            `Add-on price at index ${index}`
        );

        return total + fee;
    }, base);
}
```

Unlike silently converting malformed values with `Number(value) || 0`, this example rejects invalid numeric input instead of disguising it as a zero price.

## 8. Next Engineering Milestone

Add automated tests without changing the zero-build production deployment:

1. Extract pricing, validation, signature generation, and checkout transitions into pure modules.
2. Test those modules with Node.js’s built-in test runner.
3. Add Playwright coverage for delivery/pickup changes, GPS fallback, popup fallback, and failed form submission.
4. Document the operational reconciliation process between form records, messaging conversations, and confirmed orders.
````
