# Core Domain Model

## Purpose

The MVP is built around a small set of core entities and tightly defined operational states. The goal is to keep the system conceptually simple while supporting later expansion through modular design.

## Core entities

### Creator
A creator is a human artist or individual host in the system. Creators have public-facing pages and can be associated with one or more events.

### Event
An event is the primary sellable public object in the system. An event may be associated with multiple creators. Each event has its own public page and includes the core information needed for discovery, approval, publication, and sale.

### Booking
A booking is the customer-facing purchase object in the MVP. A booking contains a quantity of unnamed ticket units for a single event. Customers manage the booking as a whole.

### Operator
An operator is the administrative role in the MVP. Operators manage creators, events, pricing, refunds, manual bookings, publishing, and reporting.

## Event lifecycle

The MVP uses distinct event states to support a curated marketplace and controlled publishing flow.

### Draft
A creator is preparing an event or editing a new version that is not yet approved.

### Approved
The event or event version has passed operator review and is ready for publication, but is not necessarily public or bookable yet.

### Live
The event is publicly visible and bookable.

### Sold Out
The event is live but has reached its sellable capacity.

### Cancelled
The event is no longer active due to cancellation.

### Completed
The event date has passed and the event is no longer active.

## Event versioning

Approved and live events do not change directly. When a creator edits an approved or live event, the system creates a new draft version. The current approved/live version remains unchanged until the new version is reviewed and approved.

This preserves marketplace stability, avoids accidental live changes, and fits the curated approval model of the MVP.

## Event readiness for approval

An event must contain all of the following before it can be submitted for approval:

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

## Booking model

A booking is created when the customer begins checkout and the inventory is reserved.

### Reservation behavior
- reservation begins when checkout begins
- hold duration is 10 minutes
- if payment processing has started, the hold is extended by approximately 60 seconds
- booking becomes confirmed only after successful payment

### Ticket structure
- bookings contain a quantity of unnamed ticket units
- customers manage bookings as a single unit
- partial cancellation is not supported in the MVP

## Pricing model

The MVP uses a system-level default price. Only operators can change an event's price. Price changes apply only to future purchases.

## Relationship summary

- one creator can be linked to multiple events
- one event can be linked to multiple creators
- one booking belongs to one customer and one event
- one booking includes a quantity of unnamed ticket units
- operators manage all creators and all events in the MVP
