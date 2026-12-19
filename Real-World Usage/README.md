# Real-World Usage: E-Commerce Case Study

## Scenario

An online shop accepts orders for products, collects payment through a payment provider, and arranges shipment. The application must keep its order records consistent while product images and analytical reporting have different storage needs.

## Example data model

| Entity | Example fields | Purpose |
|---|---|---|
| Customer | `customer_id`, name, email | Account and contact details |
| Product | `product_id`, name, price, stock quantity | Product catalog |
| Order | `order_id`, customer, status, total, created time | Purchase record |
| Order item | order, product, quantity, unit price | Snapshot of purchased items |
| Payment | order, provider reference, status | Payment tracking |
| Shipment | order, tracking reference, status | Fulfillment tracking |

An order item stores the unit price at purchase time so that later catalog price changes do not rewrite order history. Payment card details should be handled by a compliant payment provider rather than stored directly by the shop unless the organization has the required controls and scope.

## High-level flow

```mermaid
sequenceDiagram
    participant Shopper
    participant Shop as Shop application
    participant DB as Order database
    participant Pay as Payment provider
    participant Ship as Fulfillment service
    Shopper->>Shop: Submit cart
    Shop->>DB: Validate stock and create pending order
    Shop->>Pay: Request payment authorization
    Pay-->>Shop: Approved or declined
    Shop->>DB: Record payment outcome and order status
    Shop->>Ship: Request fulfillment for approved order
    Ship-->>Shop: Shipment and tracking status
    Shop-->>Shopper: Show order confirmation or failure
```

The sequence is simplified. Production systems need idempotency keys, timeouts, retry policies, reconciliation, and clear handling for outcomes that are delayed or uncertain.

## Storage choices

- **Relational database:** Orders, customers, payments, stock movements, and their transactional relationships.
- **Object storage:** Product images, invoices, or other large files; the database stores metadata and object references.
- **Cache:** Frequently viewed catalog data where stale values are acceptable for a defined period.
- **Analytics warehouse:** Historical sales analysis, often populated asynchronously from production data.

## Important safeguards

- Use transactions and constraints for related order records.
- Prevent overselling with a concurrency-safe inventory update strategy.
- Do not assume a payment request is successful until the provider confirms it.
- Make callbacks and retryable operations idempotent.
- Restrict access to personal data and apply retention rules.
- Back up data and regularly test recovery.

## Takeaway

The case illustrates why a real application may combine multiple storage types while maintaining clear ownership and consistency boundaries.
