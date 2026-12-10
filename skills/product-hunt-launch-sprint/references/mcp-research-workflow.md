# Product Hunt MCP Research Workflow

Follow this sequence in Phase 3 so every timing recommendation and competitive insight comes directly from current Product Hunt data rather than stale blog advice.

## 1. Completed Daily Leaderboard Audit (`get_product_leaderboard`)

1. Determine today's date in `America/Los_Angeles` (Pacific Time). Exclude today because scores on a live day are incomplete or hidden.
2. Fetch `5–7` consecutive completed dates (`YYYY-MM-DD`, `limit: 10` minimum).
3. Record for every day:
   - Day of week (`Mon`–`Sun`)
   - `#1`, `#3`, `#5`, and `#10` point totals
   - Count of bootstrapped/unfunded launches vs. funded companies in Top 10
   - Count of solo-maker launches (`makers.length === 1`) in Top 10
   - Notable launches in adjacent categories (design tools, dev tools, indie SaaS, AI apps)

## 2. Launch-Day Pacing Curves (`get_launch_day_timeline`)

1. Pick `2–3` recent Top-5 launches that match the founder's profile (e.g., solo maker, design tool, open-source dev tool, bootstrapped web app) using each launch's `launches[0].slug` (not the product slug).
2. Call `get_launch_day_timeline` with `resolution: "hour"`.
3. Extract:
   - Points & comments at **`01:00 AM PT`** (Featured Homepage launches typically receive a `~55–80` pt organic floor in Hour 1, whereas unfeatured launches in the "All" feed sit near `0` pts — use this to verify Featured vs. unfeatured status on live checks)
   - Points & comments at **`04:00 AM PT`** (exact moment Product Hunt ends the randomized homepage display and locks initial rank order)
   - Midday checkpoint (**`12:00 PM PT`**)
   - Midnight close (**`00:00 AM PT` next day**)
4. Translate `00:01 AM PT`, `04:00 AM PT`, `09:00 AM PT`, and `12:00 PM PT` into the founder's local timezone (accounting carefully for PST `UTC-8` vs. PDT `UTC-7`).

## 3. Category Saturation & Competitor Gaps

1. Call `get_categories` (or inspect competitor category slugs) to identify the `2–3` exact official category slugs (`category_picker_maximum: 3`).
2. Call `search_products` for the `3–5` closest products and recent winners in the primary category.
3. For each top competitor, inspect `get_product_profile` and `get_alternatives`:
   - Exact tagline wording & length (`<= 60` chars)
   - Pricing model (`free`, `free_options`, `payment_required`)
   - User review themes (specifically **what users complain about**: paywalls, steep pricing, onboarding friction, bloat, missing platforms)
   - Maker vs. external hunter pattern

## 4. Authenticated Account & Date Selection (`get_launch_context`, `suggest_launch_days`)

Run these only when Product Hunt MCP OAuth is active:

1. Call `get_launch_context` with `url` and candidate `launch_date` values:
   - Check `eligibility.eligible` and `eligibility.blockers`.
   - Read exact `composer_limits` (`name_maximum`, `tagline_maximum`, `description_minimum`/`maximum`, `topic_picker_maximum`, `category_picker_maximum`, `promo_text_maximum`, `promo_code_maximum`).
   - Check `draft` and `resolution` (`new_product` vs. existing product).
2. If an existing draft exists (`list_my_launches`), call `suggest_launch_days` (`launch_id`) to get PH's 14-day fit ratings:
   - **`busy_day_sitewide`:** Avoid for solo/low-follower launches unless chasing raw enterprise press with strong Day-1 backing.
   - **`recommended` + `peak_traffic` (Tue–Thu):** Do not treat `recommended` as solo-friendly automatically—mid-week peak days routinely stack heavily funded and Big-Tech launches in the Top 10, compressing solo/bootstrapped tools to `#11–#15` or off the Featured Homepage unless backed by strong external distribution.
   - **`smaller_audience` + `less_competition` + `lighter_category_competition`:** Ideal on weekends (`Sat` / `Sun`) or softer Mondays for solo founders aiming for Featured Homepage placement and a Top 1–5 badge.
   - **Contests:** Note any overlapping contests on candidate days cleanly so the user decides knowingly.
   - **Editorial Review Lead Time:** Advise submitting the finalized draft (with thumbnail + custom gallery) **`48–72` hours before `00:01 AM PT`**; submitting `< 2–4` hours before midnight PT sharply raises the risk of landing in the unfeatured "All" feed.
3. Present `2–3` concrete date choices with trade-offs and let the user pick. Never call `update_launch` to commit `launchDate` without explicit confirmation.
