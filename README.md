# Secondhand Seller

XIII's system for turning a photo of an item into live listings on every marketplace that fits, then handling buyers and pick-ups.

## How it works

1. **Snap** – XIII sends photos of an item in the Secondhand Seller project chat (Claude mobile app is fine). Photos alone are enough; a note is optional. If Claude can't judge condition from them, it asks for specific extra shots.
2. **Draft** – Claude judges the item's condition and price from the photos (and local comps), then creates `items/<date>-<slug>/item.md` from `templates/item.md` with title, price, minimum price, description, category, and the list of platforms. Status: `draft`.
3. **Approve** – Claude posts the draft in chat. XIII edits ("make it $60", "drop eBay") or says **"OK to post"**. Status: `approved`. Nothing is ever posted before this.
4. **Post** – At the computer, Claude in Chrome opens each platform (already signed in) and posts using `playbooks/<platform>.md`. Each live link is recorded in `item.md`. Status: `listed`.
5. **Monitor & reply** – Claude checks each platform's inbox when Chrome is available, answers buyers using the rules below, and logs conversations in `item.md`.
6. **Pick-up** – When a buyer commits to a time, Claude adds an event to the **Secondhand Sales** Google Calendar (America/Denver) and confirms with the buyer.
7. **Sold** – Claude marks the other listings sold / deletes them, updates `TRACKER.md`, status: `sold`.

## What XIII does on mobile vs. at the computer

| On your phone (anywhere) | Needs your computer on |
|---|---|
| Send photos + notes | Posting listings (Claude in Chrome) |
| Review and edit drafts | Reading and answering buyer messages on the sites |
| Say "OK to post" | Marking listings sold / taking them down |
| Approve offers and pick-up times | |
| See pick-ups on Google Calendar | |

The computer needs: Chrome open, the Claude in Chrome extension on, and you signed in to each marketplace. Batching is the easiest way to work: approve several drafts from your phone during the day, then leave the computer on and say "post the approved items".

## Buyer rules (defaults, XIII can change)

- Pick-up only at **1385 Krameria St, Denver, CO 80220**, unless the listing says shipping.
- Accept offers at or above the item's `min_price` without asking; anything lower goes to XIII.
- Cash, Venmo, or the platform's own payment. No checks, no "I'll send a courier", no overpayment / code-verification requests (common scams) — Claude ignores and flags those.
- Claude never shares XIII's phone number or the exact address until a pick-up time is agreed.
- First firm buyer with a time wins; others get "pending, I'll let you know".

## Layout

```
TRACKER.md          one-line status of every item
platforms.md        which sites, which categories, sites XIII added
templates/item.md   blank item file
playbooks/          step-by-step posting notes per platform
items/<date>-<slug>/item.md + photos
```
