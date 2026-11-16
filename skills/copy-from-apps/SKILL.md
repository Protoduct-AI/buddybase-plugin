---
name: copy-from-apps
description: Use when the user asks to copy, mirror or bring records from another ProtoductAI app (Hachimo, Ledgie, Hearth, Fracta, Lore) into buddybase, or to see records from several of those apps side by side. Reads from that app's connector and saves to buddybase without making duplicates.
---

# Copy records from another app into buddybase

buddybase has no link of its own to the other apps. You are the bridge: read with the app's connector, save with buddybase. This works only when both connectors are connected in the same chat.

## Before you start

1. Copy only when the user asks for it in this conversation, and only the app and the period they name. If the period is open, ask ("this month?" / "everything?").
2. Check that the app's connector is connected. If it is not, say so and stop; do not ask the user to paste their data instead unless they offer.
3. If a buddybase tool returns `subscription_required`, call `get_access_status` and tell the user the status plainly.

## Steps

1. Call `list_collections`. If the app's collection is missing, call `apply_template` with the matching template and follow the hint in its result.

   | App | Template | Read with (the app's own tools) |
   |---|---|---|
   | Hachimo | `hachimo-words` | `get_srs_queue` (cards due now), `get_progress` |
   | Ledgie | `ledgie-transactions` | `list_transactions` (check `truncated`) |
   | Hearth | `hearth-meals`, `hearth-weights`, `hearth-workouts` | `get_meal_calendar`, `get_progress_summary` |
   | Fracta | `fracta-tasks` | `list_tasks`, `search` |
   | Lore | `lore-articles` | `articles_list` (follow the cursor) |

2. Read the records from the app. If the app's tool says the list was cut short, page or narrow the period until you have all of it, or tell the user what is missing.
3. For each item call `save_record` with the collection, the mapped `values`, `recordedAt` (when it happened), `source` (the app's name in lower case, e.g. `hachimo`) and `externalId` (the item's ID in the app). If the app gives no ID, build a stable one from the item itself, such as the word, or the day plus the name, and use the same rule every time.
4. Read `outcome` in each result: `created`, `updated` or `unchanged`. Saving the same `source` and `externalId` again never adds a duplicate.
5. Tell the user how many were created, updated and unchanged, and offer one next step, such as a view (`save_view`) that puts two apps side by side.

## Rules

- One direction only: app to buddybase. Never write back to the app unless the user asks for that separately.
- Copy the fields the template has. Do not copy long bodies, photos or analysis text; put a short summary in the text field instead.
- If the user deleted a copied record in buddybase, do not bring it back without asking: say it was deleted before and ask.
- Do not copy another person's data, and do not copy in the background or on a schedule on your own.
- Every change is in the history. `undo_change` reverts a wrong copy; before deleting many records, name them and get the user's confirmation.
- Do not suggest purchases or link to plans.
