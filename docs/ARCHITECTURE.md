# Architecture — VillageOps production design

This document describes how VillageOps runs in production for a village with
1,300+ units, so adopters can scale the demo up the same way.

## Components

| Component | Role |
|---|---|
| Admin app | Static single-page app used by the management team: units, charges, payments, requests, reports. |
| Owners portal | Separate static app where each owner signs in and sees only their own units and balances. |
| Supabase (Postgres) | Source of truth in the cloud: `units`, `records` (charges / payments / requests), published `unit_balances`, `audit_log`. |
| Cloudflare Workers | Hosts the static apps, runs scheduled backups, and sends push notifications. |

## Sync layer (the interesting part)

The admin app works offline-first against `localStorage`, and a small
hand-written sync layer reconciles it with Supabase:

1. **Diff push** — only changed records are upserted, keyed by stable IDs.
2. **Pull + merge** — remote changes are merged locally; the published
   `unit_balances` table is recomputed from charges minus payments so the
   owners portal never does its own arithmetic.
3. **Realtime** — Supabase Realtime channels notify open admin sessions when
   another staff member changes data.
4. **Privacy by construction** — sensitive fields (e.g. national ID numbers)
   are stripped before upload and never leave the admin device. Row Level
   Security keeps anonymous access locked out; owners reach their balances
   only through authenticated RPC functions scoped to their own units.

## The review window (spreadsheet updates)

Accountants still work in Excel, so imports go through a **review window**:
the uploaded sheet is compared line by line against current data, and every
changed line must be explicitly approved (تحديث / إلغاء) before it is
accepted. Nothing is overwritten silently — accuracy requirements in this
domain are effectively 100%, because every figure is somebody's money.

## Backups

A scheduled Worker exports all tables weekly, keeps the last 12 snapshots,
and writes a status summary per run. Per-table failures are recorded inside
the backup file so a partial backup is visible instead of silent.

## Scaling notes

- Free tiers (Supabase + Cloudflare) comfortably serve a village of this
  size; usage is monitored with an alert threshold before any limit is hit.
- The heaviest table is `records` (payments/charges); balances are published
  as a materialized per-unit table so portal reads stay O(1).
