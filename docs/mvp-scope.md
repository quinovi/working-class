# MVP Scope

## Scope goal

The MVP is designed to validate the core loop of the product:

```mermaid
flowchart LR
    Discover --> View --> Reserve --> Pay --> Confirm --> Manage
```

It is intentionally limited to the smallest product that can credibly test the selling process in a curated event marketplace.

## Included in MVP

### Platform
- web application only
- no native mobile app

### Marketplace model
- curated marketplace
- creators require manual operator approval
- events require manual operator approval

### Discovery
- event list / discovery surface
- basic free-text search
- filters by:
  - date
  - location / area
  - creator
  - category / tag

### Event detail
- public event page
- event metadata and selling information
- event page includes the required fields needed for approval and sale

### Commerce
- single-ticket purchases only
- booking as the customer-facing purchase object
- booking contains a quantity of unnamed ticket units
- all-or-nothing cancellation only
- no partial cancellation in MVP

### Reservation behavior
- reservation begins when checkout begins
- reservation hold lasts 10 minutes
- once payment processing starts, the hold is extended by approximately 60 seconds
- booking is confirmed only after successful payment

### Identity and access
- magic link authentication
- OAuth support such as Google
- account creation is not required before purchase

### Notifications
- email only
- booking confirmation
- cancellation confirmation
- refund processed
- operator-cancelled event
- reminder before the event

### Creator capabilities
- creator operational console
- create event drafts
- edit event drafts
- submit events for approval
- submit new versions of approved/live events for review

### Operator capabilities
- approve creators
- approve events
- move events from Approved to Live
- move events from Live back to Approved
- set and change pricing
- create manual bookings
- manually handle refunds and track them in the system
- access reporting and exports

### Reporting
- tickets sold per event
- gross sales per event
- refunds per event
- cancellations per event
- upcoming events list
- past events list
- creator-level totals
- export bookings / attendees to CSV

### Architecture requirements
- i18n from day one
- RTL / LTR support from day one
- API-first design
- strict authorization on every endpoint unless explicitly justified otherwise

## Explicit exclusions from MVP

The following are not part of the MVP:

- mobile app
- ticket packages
- subscriptions / monthly passes
- points / loyalty / status systems
- check-in and redemption flows
- following creators
- personalization / recommendations
- push notifications
- SMS notifications
- advanced analytics
- sales-over-time reporting
- business entity model beyond creators, events, and operators
- automated refunds
- automatic approval workflows

## Why this scope

This scope is intentionally narrow. It is meant to validate the commercial and operational viability of the product without introducing unnecessary complexity from memberships, loyalty, mobile platforms, or operationally heavy attendance tooling.
