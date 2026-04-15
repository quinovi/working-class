# Business Rules

## Marketplace model
- the MVP is a curated marketplace
- all creators must be manually approved by operators
- all events must be manually approved by operators before they can go live

## Event publication
- `Approved` and `Live` are separate states
- operators control publication by moving events from `Approved` to `Live`
- operators can move events from `Live` back to `Approved` without cancelling them

## Event versioning
- edits to approved or live events create a new draft version
- the current approved/live version remains unchanged until the new version is approved

## Event readiness
An event must include the required approval fields before it can be submitted for approval:

- title
- description
- at least one creator
- date and start time
- duration
- location
- capacity
- price
- at least one image
- category / tag

## Booking and reservation
- booking begins when checkout begins
- reservation hold lasts 10 minutes
- if payment processing has started, the hold is extended by approximately 60 seconds
- a reservation does not become a confirmed booking until payment succeeds
- operators may create manual bookings

## Ticket model
- the booking is the primary customer-facing purchase object
- a booking contains a quantity of unnamed ticket units
- customers manage the booking as a whole
- all-or-nothing cancellation only
- no partial cancellation in the MVP

## Pricing
- the system has a default price model
- only operators can change an event price
- price changes affect future purchases only

## Authentication
- MVP authentication supports magic link
- MVP authentication supports OAuth, such as Google
- account creation is not required before purchase

## Notifications
The MVP uses email only for notifications.

Emails are sent for:
- booking confirmation
- cancellation confirmation
- refund processed
- operator-cancelled event
- reminder before the event

## Cancellation and refunds
- the MVP uses a single global cancellation policy
- full refund is available until 48 hours before the event
- less than 48 hours before the event, the booking is non-refundable
- refunds are handled manually in the MVP
- refunds must still be tracked in the system
- operators may waive cancellation fees manually when appropriate

## Reporting
The MVP includes:
- tickets sold per event
- gross sales per event
- refunds per event
- cancellations per event
- upcoming events list
- past events list
- creator-level totals
- export bookings / attendees to CSV

The MVP explicitly excludes:
- sales-over-time reporting

## Internationalization
- the architecture must support i18n from day one
- the architecture must support RTL / LTR from day one

## Security and permissions
- authorization must be enforced on every endpoint by default
- endpoints without authorization must be explicitly justified
