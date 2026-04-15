# Customers

## Role summary

Customers are the end users of the MVP. Their role in the system is intentionally focused on the selling flow: finding events, reviewing event details, purchasing tickets, receiving confirmation, and managing existing bookings.

The MVP does not include broader loyalty, subscription, or attendance-management features for customers. The goal is to keep the customer experience centered on discovery and purchase.

## Customer goals
- discover relevant events
- review event details clearly
- reserve tickets during checkout
- complete payment with confidence
- receive clear confirmation and reminders
- view existing bookings
- cancel eligible bookings

## What customers can do in the MVP
- browse the public event list
- use basic free-text search
- filter events by date, area, creator, and category / tag
- open event pages
- begin checkout and reserve inventory
- complete payment
- receive booking confirmation by email
- access booking information
- cancel a booking if it is still within the refundable window

## Booking model from the customer perspective

In the MVP, the booking is the main purchase object the customer interacts with. A booking contains a quantity of unnamed ticket units for one event.

Customers manage the booking as a whole. The system does not support named attendees or partial cancellation in the MVP.

## Authentication and identity

The MVP supports:
- magic link
- OAuth, such as Google

Account creation is not required before purchase. The identity approach is intentionally lightweight in order to reduce friction.

## Key customer constraints in MVP
- single-ticket purchase model only
- no packages or subscriptions
- no loyalty or points system
- no check-in tools
- no personalization or creator-following
- all-or-nothing booking cancellation only

## Customer-facing trust requirements

Because the MVP is focused on selling, customer trust is especially important. The experience should clearly communicate:
- reservation state
- remaining hold time during checkout
- event price
- refund eligibility
- booking confirmation state
- reminder and cancellation communication

## Why this role definition matters

The customer role in the MVP is intentionally narrow and purchase-oriented. This keeps the first version focused on validating whether users can move smoothly from discovery to paid booking in a curated marketplace.
