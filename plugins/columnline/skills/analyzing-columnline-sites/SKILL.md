---
name: analyzing-columnline-sites
description: Read Sites traffic, inquiries, conversion and revenue evidence through Columnline. Use for performance questions, period comparisons, funnel diagnosis or source coverage checks.
---

# Analyzing Columnline Sites

## In plain English

Read Sites traffic, inquiries, conversion and revenue evidence through Columnline. This follows the work your account can access and shows what the evidence actually proves.

## Workflow

Discover authorized Sites and analytics tools with `using-columnline`, then select the tenant and Site or saved list. Use the returned live analytics model rather than rebuilding a competing report from partial tables.

## Tools

| Need | Tool |
|---|---|
| Which Sites this person can read, with their `card_id` | `sites_list` |
| Traffic, scorecard, comparisons, channels, funnel | `sites_analytics` |
| Google searches a Site showed up for | `sites_search_terms` |
| Inquiries (Leads) from a Site, and one inquiry in full | `sites_leads`, then `sites_lead_read` |
| Outreach attributed to a Site | `sites_outreach` |
| The Analytics page's saved cards, and one card opened | `analytics_cards_read`, then `analytics_card_read` |

All are read only. Changing a page or a saved account link is `editing-columnline-sites`.

Choose comparable reporting windows and retain the returned timezone and metric definitions. Read source completeness and freshness before interpreting changes. Unavailable, delayed and partial data are not zero. Do not sum overlapping site totals, average rates without their denominators, or compare a partial period with a full period without making that limit clear.

Keep inquiries, booked meetings, held meetings, confirmed sales and collected cash separate. Use the source's adopted attendance and conversion rules; do not invent a new cohort model to answer a simple question. A financing commitment is not collected cash.

For where a Site ranks on Google, use `sites_search_terms` with the Site's card. It reads the saved daily Search Console pull: each search term's impressions, clicks, average position and the page Google showed most. Narrow it with `contains` or a list of exact `phrases`. Say the window dates and how fresh the pull is. A Site with no connection or no saved pull is missing, not zero, and a phrase with no impressions has no position.

## Known limits of the Sites tools (checked 2026-11-13)

- `sites_analytics` answers only in `UTC` or `America/New_York`; there is no Denver day yet. Say which zone a number uses.
- One Site for 7 days returned about 52,000 characters. Ask for one `cardId` and a short `range`, and quote only the tiles you need.
- A Site whose runtime is not activated (Columnline Guides today) has no visits. Report it as not measured, not as zero.
- For the full map of Sites jobs, screens and tools, load `operating-columnline-sites`.

Lead with the actual business result, then the source-backed explanation and the next useful action. Include reporting window, denominator and missing source when they affect the conclusion. Use authorized lead history for drill-down, retaining Sites scope. If a requested source is missing, report the specific limitation and available evidence rather than inventing a total.

To change columnline.com itself (page copy, posts, case studies, keyword pages) or ship a Sites change, load `running-the-front-door`.

Generated from columnline-ops .claude/skills/analyzing-columnline-sites; edit the source.
