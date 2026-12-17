---
name: sell-used-items
description: Research pricing and draft and publish used-item listings on Craigslist and Facebook Marketplace using the user's photos and logged-in browser tabs. Use when the user wants to sell or cross-post a used item on these platforms.
---

# Sell Used Items

Take the user's basic item details and photos through research, price agreement, and posting on Craigslist and Facebook Marketplace. Default to both platforms unless the user specifies otherwise.

## Intake and browser prerequisites

Use the available computer-use capability to inspect the user's existing, logged-in Craigslist and Facebook Marketplace tabs and later create the listings. If the environment provides a computer-use skill, read it; otherwise follow the available computer-use tool's documentation. Do not assume a particular skill name or browser implementation exists.

If browser access or a signed-in tab is missing, ask the user to open or sign in to the relevant platform. Continue independent research and drafting while they do so. Let the user handle login challenges.

Read the supplied details, links, and photos before asking questions. Establish the item identity, actual condition and defects, included accessories, approximate pickup area, and any timing or price preferences. Ask only for missing facts that matter; defer category-specific questions until research reveals what buyers need. Do not infer functionality, exact model, dimensions, age, or ownership history from appearance alone.

Inspect the supplied photos and choose a clear lead image followed by useful detail and defect photos. Use the actual item photos. Flag visible private information before uploading; do not substitute stock or generated photos or conceal defects.

## Parallel research

Orchestrate these research subagents concurrently using the available delegation tools:

1. **Original item information:** When the user supplies an original product link, manual, receipt, or other source, inspect it for the exact model, variant, specifications, dimensions, included components when new, and original retail price if available. Separate source specifications from facts confirmed about this used item. Skip this agent when no original source is supplied.
2. **Same-item listings:** Search for current used listings for the exact model, prioritizing Craigslist and Facebook Marketplace near the pickup area. Broaden geography or use close variants only when exact matches are sparse, labeling the difference. Gather price, condition, accessories, location, listing age when visible, status, and source links. Distinguish asking prices from verified sold prices; disappearance does not prove a sale.
3. **Category expectations and tone:** Inspect several comparable used listings in the category. Identify useful fields buyers expect, common questions, and the platform's typical concise phrasing. Return a short missing-information checklist and tone observations grounded in examples.

Give each agent the relevant item facts, location, source links, and its specific assignment. Require links and a brief note on evidence quality or access gaps. Research is read-only: no contacting sellers, posting, or changing account settings. Keep each agent in its own browser tabs if isolated control is supported; never let agents concurrently manipulate a shared tab or desktop. If necessary, have agents use web research while the parent handles authenticated browsing serially. If delegation is unavailable, disclose that limitation and perform the three research tracks yourself.

## Synthesize and agree on the listing

Reconcile conflicting model or condition information before presenting it as fact. Use close local used comparables as the primary pricing evidence; account for condition, accessories, and the user's sale timeline. Deduplicate cross-posted comparables. Do not mechanically average unrelated variants or treat retail price as used market value.

Present a compact recommendation with a suggested asking price and currency, a plausible range, and a few linked comparables explaining the recommendation. State when evidence is sparse or only asking prices are available. Default to the same price on both platforms; explain any proposed difference. Keep any private negotiation floor out of the listing.

Bundle remaining questions into one concise request: unconfirmed buyer-relevant facts, essential platform fields, and whether the user agrees to the proposed price. Prepare the platform-specific titles and descriptions for review alongside the recommendation whenever enough facts are known. Resolve remaining answers into final drafts before publishing. Wait for agreement on price; prior explicit approval of a price counts, and a new price requires agreement.

When the user has requested posting, their agreement on the price and material listing details authorizes posting on the requested platforms. Do not add a redundant publication confirmation. A request for research or drafts alone does not authorize publication.

## Listing voice

Write like a straightforward local seller: a few casual sentences or fragments in short paragraphs. Start with what the item looks like and a useful feature, then mention condition and pickup. Natural complete sentences are fine; do not force every fact onto a separate line or turn the description into a specification checklist. Follow the tone of actual comparable listings inspected during research, with the user's examples and corrections taking priority.

- Searchable title: brand, model, item type, and a useful distinguishing detail.
- Description: a brief physical description and practical benefit, followed by condition, relevant dimensions, included items, defects, and agreed pickup or delivery terms. Include useful details without making the listing read like a product catalog.
- Treat purchase price, purchase year, and original retailer as research and pricing context by default. Leave them out of the public description unless the user asks to include them. Supplying background information does not mean every fact belongs in the ad.
- Borrow the brevity and conversational rhythm of comparable posts, not their factual claims. Use claims such as “solid wood,” “vintage,” or “high quality” only when supported for this item; do not invent them to match an example.
- Plain and brief. No hype, emoji clutter, invented backstory, or filler such as “Elevate your space.”
- Include “firm,” “OBO,” “cash only,” “no holds,” or similar terms only if the user chose them.
- Use the agreed general pickup area. Do not publish a home address, phone number, or other personal contact detail without explicit authorization.

Example of tone, using confirmed facts only:

> Modern extendable dining table in a light wood finish with angled legs. Built-in butterfly leaf stored underneath — compact for everyday use, extra room for guests when needed.
>
> Good condition with some surface scratches from normal use, shown in photos. Sturdy, no wobble. Extension working normally.
>
> Table only, no chairs. Pickup in [agreed neighborhood], legs removable for transport. $[approved price] OBO.

The example's features, condition claims, and OBO term apply only when confirmed by the user or other reliable evidence; adapt them to each sale.

## Publish and verify

The parent agent owns publication. Use computer use in the logged-in tabs to select the appropriate category, fill required fields, upload the selected photos, and enter the approved price and platform-specific copy. If a required field needs an unknown fact, ask rather than inventing an answer. Do not silently accept a prefilled precise location or public contact detail.

Before submitting each listing, inspect the populated form or preview for item identity, price, condition, description, photo order, pickup area, and audience. Limit publication to the requested marketplaces. Paid promotions, fees, additional groups, and sharing to a personal feed require specific authorization.

Submit each listing once, then verify the resulting URL and visible status. Distinguish published, pending review, draft, and failed states. If a submission times out or produces ambiguous feedback, check the user's listings before retrying to avoid duplicates. If one platform succeeds and the other is blocked, preserve the successful listing and report the remaining blocker; do not repost the successful one.

Finish with each listing's link and actual status, the asking price, and any remaining action needed from the user. Do not claim a listing is live without observing confirmation. Buyer replies, negotiations, and later listing changes are outside this workflow unless requested.
