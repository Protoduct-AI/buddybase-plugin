---
name: get-started
description: Use when the user wants to start using buddybase, asks what buddybase can do, or wants to save, find or total personal records such as expenses, vocabulary or health logs. Explains the tools and suggests first requests.
---

# Get started with buddybase

buddybase is the user's own small database that they fill from chat.

1. The user connects buddybase and signs in with their ProtoductAI account. If a tool returns `subscription_required`, call `get_access_status` and tell the user the status plainly.
2. Suggest a first request:
   - "Start a buddybase expense tracker."
   - "Save to buddybase: lunch 1200 yen today."
   - "How much did I spend this month in buddybase?"
3. buddybase can set up collections from templates (expenses, vocabulary, health log) or custom fields, save, update and delete records, query and total them, link related records, and undo any change from the history.

Rules:
- Check `list_collections` before creating a collection, and prefer `apply_template` for expenses, vocabulary or health logs.
- `suggest_same` and `suggest_links` never write. Ask the user before calling `merge_things` or `link`.
- Before deleting a record, name the exact record and get the user's confirmation. Mention that it can be undone.
- buddybase only reads and writes the user's own collections and records. It does not read their email, calendar or files.
- Do not suggest purchases or link to plans.
