# Billing and safety

Prices and limits can change. Before you quote a number or start a paid action, call `get_billing_rules` (VOC Insight MCP) and use `prepare_space.estimatedPoints` for a specific social collection plan. For ecommerce reviews, use the 0.8-points-per-result rule from the live [reviewCollection overview](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) and the response `pointCost`.

Pangolinfo billing is pay-as-you-go. Official site copy also describes a Free plan with 60 credits per month and no credit card required; confirm the current plan in the [Console](https://tool.pangolinfo.com/). `get_context` returns `billingMode`:

- `prepaid`: deduct from the Pangolinfo points balance
- `postpaid`: settle on the account’s billing cycle

Documented unit prices are the same in both modes; only settlement differs.

## Social collection (VOC Insight MCP)

Official customer access guide formula:

```text
points = brands * weighted_channel_units * keywords * pages * 12
```

Channel weights from that guide:

- Ordinary social channels and `threads` = 1 unit
- `reddit` = 2 units
- `amazon_reviews` does not participate in this collection formula

`create_space`, `refresh_brand`, and `setup_brand` are billed when collection is accepted, using the estimate. Always show industry, platforms, English keywords, page count, `estimatedPoints`, and any estimated time from `prepare_space` (or an equivalent planning tool) and wait for explicit user confirmation.

Do not hard-code other numeric limits (maximum brands, keywords, or pages). Use the plan returned by `prepare_space` and the live `social_capabilities` schema.

No public QPS or daily call cap was documented at draft time. Do not invent one. Collection is an asynchronous job, not a synchronous page scrape. Timeout and retry behavior matter more than a rate limit.

## Reading data is free

Browsing already generated VOC reports, metrics, post lists, sentiment, voice share, competitor comparisons, and risk alerts is free. Prefer those tools, plus `get_social_voc_report_kit` or `get_brand_summary`, before proposing paid analysis.

## Follow-up analysis: 600 points

Official access-guide pricing: `report_follow_up_analysis` = 600 points per successful run. Confirm with `get_billing_rules` before you state this to the user.

- Sync tool: `report_follow_up_analysis` returns the report directly and is billed on success.
- Async path: `report_follow_up_analysis_async` starts free; 600 points are recorded when the job reaches `done`. Repeat polls of the **same** job should not double-charge.
- If the client or network path may time out on a long synchronous call, use the async tools.
- Never start a second analysis job as an automatic retry.

AI deep analysis happens after collection. It is not part of collection itself.

## Persona is expensive — confirm first

Persona generation and interview questions are billed separately and can cost much more than a single 600-point follow-up analysis. Always call `get_billing_rules` and get explicit approval before `generate_persona_voc`, `ask_persona`, or `ask_all_personas`.

Previously published tool documentation described:

- `generate_persona_voc`: 99 credits = 59,400 points per generation
- `ask_persona` / `ask_all_personas`: 1 credit = 600 points per request (`ask_all_personas` not multiplied by the number of personas)

Those help-center URLs were not stably available at draft time. Treat the figures as provisional until the live billing rules confirm them.

Persona interviews are simulated analysis, not real customer testimony.

## Ecommerce reviews: 0.8 points per valid result

See [review-collection.md](review-collection.md) for the full table. Summary:

- Reviews: 0.8 points per unique review in one response (10 reviews = 8 points)
- Product detail: 0.8 points per product, including a product with zero reviews
- Valid empty reviews: 0 points
- Confirmed invalid resource: 0.8 points, `retryable=false` — do not retry
- Timeouts, local validation errors, service failures, unclassified errors: 0 points
- Trust `pointCost`, not HTTP status alone
- Separate requests, including later pages and cached successes, are billed separately
- Official Pangolinfo MCP pricing adds no MCP surcharge on top of these REST prices

Estimate the cost of additional pages and confirm before paging deeply.

## Hard safety rails

1. Estimate, then get confirmation, then collect or analyze.
2. Reuse an existing brand or space when one already fits (`list_brands` → `get_brand` → `diagnose_brand`).
3. Do not `create_space` or `refresh_brand` while a job is running. Poll `get_refresh_progress` / `wait_for_refresh`.
4. Do not auto-retry a call that may already have been accepted and billed. This includes collection, refresh, setup, follow-up analysis, persona generation, and ecommerce calls with a billable `pointCost` or `UPSTREAM_INVALID_RESOURCE`.
5. If a result is ambiguous (timeout after a paid call was sent, missing `pointCost`, unclear `retryable`), stop and ask the user. Use `explain_error` when you have an error payload.
6. Keep source posts or review records attached to conclusions.
7. Do not invent prices, platforms, or tools.

## Common errors

| Symptom | What to do |
| --- | --- |
| 401 / AUTH | Check that a Permanent API Key was sent, then reconnect the MCP session. Do not keep retrying the same bad key. |
| `BAD_INPUT` | Fix parameters from the error text. If `brandId` is missing, call `list_brands`. |
| `DATA_NOT_READY` | Call `diagnose_brand`. If new data is needed, confirm cost, then `refresh_brand`. |
| `REFRESH_IN_PROGRESS` | Wait with `get_refresh_progress`. Do not start another collection. |
| `BRAND_NOT_FOUND` / 404 on a brand | The `brandId` is missing or not owned by this account. Use `list_brands`. |
| `totalPosts=0` after a finished job | Collection ran but found no usable posts. This is not an MCP outage. Improve the official English brand name, English keywords, or platforms, then estimate and confirm before collecting again. |
| Insufficient balance | Send the user to the [Console](https://tool.pangolinfo.com/) or their account admin to add credits. |
| Ecommerce `PRODUCT_NOT_FOUND` + `retryable=false` | Do not retry. A confirmed invalid resource may already have cost 0.8 points. |
| Ecommerce HTTP 502 `UPSTREAM_HTTP_404` / `UPSTREAM_HTTP_410` | Not a confirmed invalid resource in the documented sense; that response is 0 points. Do not loop retries. Report the error and ask. |

If the user needs Pangolinfo support, collect: tool name, raw MCP error, `requestId`, and any `ref=...` call reference. Do not include the API key.
