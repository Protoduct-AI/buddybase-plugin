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
3. buddybase can set up collections from a catalog of 60+ templates (expenses, sleep, mood, reading, pets, hobbies, travel and more) or custom fields, save, update and delete records, query and total them, link related records, and undo any change from the history.

Rules:
- Check `list_collections` before creating a collection. When the user wants to start tracking something, search `browse_templates` first and add the best match with `apply_template`; use `create_collection` only when nothing fits. The new collection can be used with `save_record` right away.
- `suggest_same` and `suggest_links` never write. Ask the user before calling `merge_things` or `link`.
- Before deleting a record, name the exact record and get the user's confirmation. Mention that it can be undone.
- buddybase only reads and writes the user's own collections and records. It does not read their email, calendar or files.
- Do not suggest purchases or link to plans.
