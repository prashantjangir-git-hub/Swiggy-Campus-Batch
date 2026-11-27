# 🛵 Swiggy Campus Batch

**One campus. One delivery batch. Better value.**

A concept for Swiggy's campus innovation challenge: *What should Swiggy build next for India's college students?*

**Live prototype:** https://prashantjangir-git-hub.github.io/Swiggy-Campus-Batch/

**Slide deck:** [swiggy_campus_batch_deck_v2.pdf](swiggy_campus_batch_deck_v2.pdf)

> Concept for discussion. This is not an official Swiggy product or proposal.

---

## The idea

Students in the same campus area join a scheduled food-order batch from one restaurant. Each student orders and pays individually. Swiggy consolidates the orders into one rider trip to a shared campus pickup point, so the delivery cost is split across the group. The more students who join, the lower everyone's fee.

## The problem

For students, a delivery fee can make a modest meal feel expensive. Group ordering helps, but it is awkward: one person usually coordinates everyone's choices and payment.

## Evidence from campus

We surveyed **50 students** and held **5 interviews**.

| Finding | Result |
|---|---|
| Delivery fee is above 10% of the bill | **70%** (35 of 50) |
| Call a ₹11–30 delivery fee fair | **74%** (37 of 50). Only 10% say ₹0–10 |
| Open to a shared pickup point | **88%**: 58% yes + 30% maybe, 12% no |
| Would wait 10+ minutes for cheaper delivery | **56%** (28 of 50). Only 22% would wait 20+ |

Heavy orderers were the most enthusiastic: 7 of the 8 students who order 5+ times a week said a clear yes to shared pickup. That is a small sample, so it is a direction to test, not a conclusion.

**How this shaped the design:** fee tiers in the ₹15–25 band, a 10–15 minute wait window, and pickup points near hostels.

## How the prototype works

Open `index.html` in any browser. There are three tabs:

1. **Student view:** pick a restaurant and meal, join tonight's batch, watch your delivery fee drop by tier as the batch fills, and follow five simulated stages (forming, confirmed, preparing, on the way, delivered). A streak reward and hostel leaderboard show the loyalty idea.
2. **Swiggy ops view:** live numbers for orders per batch, rider trips, delivery cost per order and net gain versus solo delivery. Three assumptions are adjustable.
3. **Survey evidence:** the headline survey results and how they shaped the design.

### Fee tiers

| Students in batch | Student pays |
|---|---|
| Under 4 | ₹30 (the student is notified and can switch to normal delivery or cancel free) |
| 4–7 | ₹25 |
| 8–11 | ₹20 |
| 12+ | ₹15 |

## Business case (illustrative)

Assumptions: ₹35 solo fee paid by a student (our estimate from survey bins), ₹60 rider cost per solo trip, ₹3 per extra drop, 10 orders per rider trip.

| Batch size | Student pays | Saves vs solo | Rider cost / order | Swiggy delivery margin / order |
|---|---|---|---|---|
| Solo today | ₹35 | n/a | ₹60 | −₹25 |
| 4 students | ₹25 | ₹10 | about ₹17 | about +₹8 |
| 8 students | ₹20 | ₹15 | about ₹10 | about +₹10 |
| 12 students (2 riders) | ₹15 | ₹20 | about ₹12.5 | about +₹2.5 |

These numbers are placeholders to be replaced with real pilot data.

## Pilot plan

One nearby restaurant, one designated pickup point, four weeks, with permission from the campus and the restaurant partner. Proposed measures (targets to calibrate with Swiggy ops):

- Batch fill rate (4+ students in 70% of batches)
- Orders consolidated per trip (6+ on average)
- Delivery cost per order (at least 30% below the solo baseline)
- On-time pickup (90% or better)
- Repeat use (40% of students join 2+ batches)
- Student satisfaction

## Scale path

1. One hostel, one restaurant, dinner window.
2. More pickup points and restaurants, lunch and late-night windows, rewards streaks.
3. Other campuses, with natural links to Instamart and Dineout.

## What this demo proves, and what it doesn't

It demonstrates the student flow, tiered fee, wait window, simulated tracking, ops view and survey evidence. It uses illustrative restaurants and prices. It does **not** connect to Swiggy systems, process payments or place real orders. Survey results are stated preferences from a small sample, and interview notes are themes, not verbatim quotes. Real savings and operational feasibility need a pilot.

## Files

| File | What it is |
|---|---|
| `index.html` | Interactive prototype (single file, no dependencies) |
| `swiggy_campus_batch_deck_v2.pdf` | Slide deck |
| `README.md` | This file |

## Run locally

No install or build step. Download `index.html` and open it in a browser.
