# My Bookings

## Purpose

My Bookings is the customer-facing booking management area in the MVP. Its purpose is to let customers review their existing bookings and cancel eligible bookings under the global cancellation policy.

## Primary user
- customer

## Main goals
- view existing bookings
- understand booking status
- review essential event details
- cancel eligible bookings

## Core capabilities in MVP
- display upcoming bookings
- display past bookings
- show booking-level information
- support booking cancellation when still eligible
- reflect booking changes such as cancellation or refund tracking

## Booking model in this screen
Customers manage bookings as whole purchase objects. A booking contains a quantity of unnamed ticket units for a single event.

The MVP does not support:
- named ticket management
- per-ticket actions
- partial cancellation

## Required information shown
Each booking entry should clearly show:
- event title
- date and start time
- location
- quantity
- booking state
- cancellation eligibility or finality

## Cancellation behavior
The MVP uses one global cancellation rule:
- full refund until 48 hours before the event
- non-refundable after that

Refund handling is manual in the MVP, but the system should still reflect the relevant booking state clearly.

## Why this screen matters

The MVP is not only about selling; it is also about maintaining trust after the sale. My Bookings is where that post-purchase trust is operationalized for customers.
