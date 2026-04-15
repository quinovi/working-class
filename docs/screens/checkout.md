# Checkout

## Purpose

The Checkout screen is where the customer moves from purchase intent into a temporary reservation and payment flow. In the MVP, this is one of the most important trust-sensitive screens in the product.

## Primary user
- customer

## Main goals
- communicate reservation state clearly
- show the remaining hold time
- allow the customer to complete payment confidently
- minimize drop-off during purchase

## Core behaviors in MVP

### Reservation starts at checkout
When the customer begins checkout, the system starts a reservation hold for the requested quantity.

### Hold duration
- default hold duration: 10 minutes
- if payment processing has already started, extend the hold by approximately 60 seconds

### Booking confirmation rule
The booking is not confirmed until payment succeeds.

## Required information shown
The checkout experience should clearly show:
- event title
- selected quantity
- price
- total price
- reservation status
- countdown timer / time remaining
- payment action state

## Key UX requirement

The countdown must be explicit and easy to understand. The customer should always know:
- that the tickets are only temporarily held
- how much time is left to complete payment
- whether payment is still in progress

## Payment model
The MVP uses a single payment processor. The product should be designed with a provider abstraction, but the first release uses one configured processor.

## What this screen explicitly does not do in MVP
- support packages or subscriptions
- support partial cancellation logic
- support complex payment-method switching across multiple providers
- support check-in or post-purchase attendance tools

## Why this screen matters

The checkout screen is where trust, clarity, and conversion matter most. If the reservation state or payment status is unclear, the product will fail at its core purpose.
