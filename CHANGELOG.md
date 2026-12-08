# Changelog

## 1.0.0 (2026-12-08)

First public release.

- **post2all** node:
  - Post: create a draft, schedule, or publish now; update, get, list, cancel, retry, delete; delete a published post from one platform; post analytics; retry or cancel a first comment.
  - Account: list and inspect connected accounts, account analytics and per-post account analytics, publishing schema and dynamic publishing options, supported platforms, disconnect.
  - Media: upload from a public URL or from binary data. Media items take alt text and, for Instagram, people tags.
  - Profile: list profiles. Every operation can be scoped to one profile.
  - Create requests carry an idempotency key derived from the workflow, execution, and item, so n8n retries never publish twice.
  - Usable as a tool by n8n AI agents.
- **post2all Trigger** node: starts a workflow on post, account, and billing events. Every delivery is checked against its HMAC-SHA256 signature and timestamp, deliveries are rejected while the signing secret is empty, and duplicate deliveries are skipped.
