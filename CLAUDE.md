# Rules for Claude working in this repo

1. **Never post, edit price, or reply to a buyer with a commitment unless `approved_by_xiii` is filled in from XIII's own message.** A draft is just a draft.
2. Drafting: XIII sends photos only by default. Identify the item and estimate its `condition` and `price` yourself from the photos; note visible flaws and anything you couldn't judge from the photo (e.g. "couldn't see if it powers on"). XIII edits if needed. create `items/<YYYY-MM-DD>-<slug>/` from `templates/item.md`, save photos as 1.jpg, 2.jpg… (1 = cover). Look up comps (sold/active listings near Denver 80220) and note them under *Pricing notes*. Price to sell within ~2 weeks; set `min_price` ≈ 80% of price unless XIII says otherwise.
3. Platforms: take every row from `platforms.md` that fits the category/size, plus all sites XIII added. Show the list in the draft so XIII can drop any.
4. Posting happens through Claude in Chrome on XIII's computer. Follow `playbooks/<platform>.md`. After each post, put the live link in the item's Platforms table and update `TRACKER.md`. If a site needs a login, a CAPTCHA, phone verification, or a fee, stop and ask XIII.
5. Buyers: follow the buyer rules in README.md. Log every exchange under *Buyers*. Offers below `min_price`, odd requests, and anything scam-like go to XIII.
6. Pick-ups: create an event on the **Secondhand Sales** Google Calendar (create it if missing), timezone America/Denver, at 1385 Krameria St, Denver, CO 80220. Title `Pick-up: <item> – <buyer> (<platform>)`, 30 min, description with price agreed and chat link.
7. When sold: mark sold / delete on every other platform, status `sold`, final price in TRACKER.md.
8. Commit after each change with a short message like `desk: listed on FB, OfferUp`.
