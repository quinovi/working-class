# Creator Workflow

## Purpose

The creator workflow in the MVP defines how supply enters and evolves inside a curated marketplace. It is intentionally structured around operator control rather than self-serve publishing.

## Workflow overview

### 1. Creator is approved
A creator must first be approved by an operator before participating in the marketplace.

### 2. Creator creates a draft event
The creator uses the event editor to create a draft event and populate the required fields.

Required fields before approval submission:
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

### 3. Creator submits the event for approval
Once the event is complete, the creator submits it for operator review.

### 4. Operator approves the event
If approved, the event moves into the `Approved` state.

### 5. Operator publishes the event
Publication is a separate step. An operator may move the event from `Approved` to `Live`.

### 6. Creator edits an approved or live event
If a creator wants to update an approved or live event, the system creates a new draft version rather than changing the current approved/live version directly.

### 7. Operator reviews the new version
The new version must be reviewed and approved before it replaces the currently approved/live version.

## Key rules that shape the workflow
- curated marketplace
- creator approval is manual
- event approval is manual
- Approved and Live are separate states
- versioned edits protect live content from direct change
- operators control price and publication

## Why this workflow matters

The creator workflow reflects one of the central design choices of the MVP: quality and control are prioritized over self-serve flexibility. This keeps the first release operationally safer while preserving a path to later evolution.
