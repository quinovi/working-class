# Customer Journey

## Purpose

The customer journey in the MVP is focused on the selling flow. It begins with event discovery and ends with booking management after purchase.

## Journey overview

### 1. Discover events
The customer enters the public discovery experience and browses the event list. They can use:
- basic free-text search
- filters by date, location / area, creator, and category / tag

### 2. Open an event page
The customer opens a public event page to review:
- title
- description
- creators
- date and start time
- duration
- location
- price
- category / tag
- image(s)

### 3. Begin checkout
When the customer begins checkout, the system reserves the requested quantity and starts the hold timer.

Key rule:
- hold duration is 10 minutes
- once payment processing starts, the hold is extended by approximately 60 seconds

The UI should clearly communicate that the reservation is temporary and should show the remaining time.

### 4. Complete payment
The customer completes payment through the configured processor. The booking becomes confirmed only after successful payment.

### 5. Receive confirmation
After payment succeeds, the customer receives:
- booking confirmation in the product
- booking confirmation email

### 6. Manage booking
The customer can later access the booking through the booking-management area and, if still eligible, cancel the booking according to the refund policy.

## Key rules that shape the journey
- single-ticket-only commerce model
- booking is the main customer-facing purchase object
- unnamed ticket units only
- all-or-nothing cancellation
- email-only notifications
- no check-in in the MVP

## Why this journey matters

This is the core user journey the MVP is designed to validate. If the product cannot make this flow clear, fast, and trustworthy, then the MVP does not achieve its main purpose.
