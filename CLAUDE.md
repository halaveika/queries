# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is an e-commerce data utilities project that provides query functions for a SQLite database. The project uses TypeScript with ES2022 modules and strict mode. The intended use is a daily cron job (`src/main.ts`) that monitors pending orders and sends Slack alerts to `#order-alerts` for orders pending more than 3 days. Slack integration lives in a separate file (not inside `src/queries/`).

## Development Commands

```bash
# Install dependencies and initialize database
npm run setup

# Run the main entry point
npx tsx src/main.ts

# Run the Claude Agent SDK script
npm run sdk
```

No test framework is configured — `npm test` exits with an error by design.

## Project Structure

- `src/main.ts` - Entry point: opens `ecommerce.db` and calls `createSchema`
- `src/schema.ts` - All `CREATE TABLE IF NOT EXISTS` statements for the 12-table schema
- `src/queries/` - All query modules (see Critical Guidance below)
- `sdk.ts` - Claude Agent SDK integration scaffold (root-level)
- `task.md` - Current project task description

## Database Schema

12 tables for a complete e-commerce system. Key relationships:

- `orders` → `customers` → `addresses`
- `order_items` → `orders` + `products`
- `inventory` → `products` + `warehouses` (tracks `quantity_available` and `quantity_reserved`)
- `categories` is self-referential via `parent_category_id`
- `order_items` status values: `pending / processing / shipped / delivered / cancelled / refunded`
- `promotions` discount types: `percentage / fixed / free_shipping`

See `src/schema.ts` for column-level detail.

## Working with Queries

All query functions take `db: Database` as the first argument and return a `Promise`. Each query file defines TypeScript interfaces for its return types.

- Single record: `db.get()` — resolves `undefined` when not found
- Multiple records: `db.all()` — resolves empty array when not found

```typescript
export function getCustomerByEmail(db: Database, email: string): Promise<Customer | undefined> {
  const query = `SELECT * FROM customers WHERE email = ?`;
  return new Promise((resolve, reject) => {
    db.get(query, [email], (err, row) => {
      if (err) reject(err);
      else resolve(row);
    });
  });
}
```

## Hooks

Two Claude Code hooks run automatically on every file edit:

- **PreToolUse** (`query_hook.js`): Uses the Claude Agent SDK to detect duplicate query functions across `src/queries/`. Blocks the edit if a duplicate is found.
- **PostToolUse** (`tsc.js`): Runs Prettier formatting and `tsc` type-checking after every edit.

## Critical Guidance

- All database queries must be written in `./src/queries/`
