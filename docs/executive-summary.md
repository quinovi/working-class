# Executive Summary

## Purpose

This document outlines the scope, boundaries, and design direction of the **Working Class** MVP — a curated event marketplace for short cultural visits to creators' working spaces.

## What the MVP is

Working Class is an event-based web product centered around short cultural visits to creators’ working spaces. In the MVP, the system is focused on the **selling process**: discovering events, viewing event details, reserving inventory during checkout, paying for tickets, receiving confirmation, and managing bookings.

The MVP is intentionally designed as a **curated marketplace**. Creators and events are both manually approved by operators. This keeps the supply side controlled and consistent during the earliest stage of the product.

## What the MVP includes

The MVP includes:

- a web application
- public event discovery and event pages
- basic free-text search and core filters
- single-ticket purchases only
- reservation hold during checkout
- payment through a single processor
- booking confirmation and email notifications
- customer booking management
- creator event management through an operational console
- operator approval, publication, refund tracking, and reporting workflows
- architecture designed for i18n and RTL/LTR from day one

## What the MVP does not include

The MVP does **not** include mobile apps, subscriptions, ticket packages, loyalty systems, check-in flows, personalization, advanced analytics, or multiple processor abstractions in production use. These are intentionally deferred in order to validate the core marketplace and selling flow with the smallest credible scope.

## Open questions

Key areas where the MVP scope may benefit from further scrutiny:

- whether the scope is focused enough for launch
- whether anything essential is missing from the core selling flow
- whether anything currently included should be deferred
- whether the operator-heavy model is appropriate at this stage
- whether this foundation supports later expansion well enough

## Design intent

The MVP is intentionally designed around several core principles:

- modular and extensible domain design
- API-first architecture
- i18n and RTL/LTR readiness from day one
- strict authorization and permission enforcement
- abstracted integrations
- operator-controlled marketplace quality
- modern, trustworthy, low-friction UX

## Conclusion

This site defines the MVP scope and implementation direction. It is not a full long-term product blueprint — it captures the smallest credible version of the product that validates the core marketplace and selling flow.
