# 02 - Problem and Principles

## 1. The Problem

Volontariapp thrives on event creation and community participation. Currently, points motivate neither:

- The creator sets point values arbitrarily, rendering points meaningless and subject to artificial inflation.
- All registered participants receive the same amount, regardless of duration, actual effort, or event scale.
- The creator receives zero points, despite having organized the event.
- Early registration receives no reward, even though early commitment is what drives event momentum.

## 2. Objectives

1. Award points that scale with genuine effort: duration, confirmed attendee count, and fill rate.
2. Reward early registrants without creating an insurmountable gap: an early registrant earning 40,000 points while others get 200 would discourage participation. The first-rank bonus must represent a bounded percentage over average.
3. Reward the creator based on equivalent effort metrics, with a bonus comparable to a top attendee, rather than an overwhelming margin.
4. Keep the model easy to explain to an end-user in a single sentence.
5. Keep calculation strictly asynchronous, idempotent, and replayable (see [06](06-flux-asynchrone.md)).

## 3. Design Principles

| Principle | Application |
| :--- | :--- |
| Event total is established before distribution | The prize pool `P` does not depend on participant rank. Ranks only partition it: an early registrant bonus is balanced by fractional reductions across later ranks. |
| Attendance is authoritative | Only confirmed attendees count (prevents registration farming). |
| Slow and bounded descending bonus | Weight `w_i = i^-0.3`: gentle decay, with every share capped at +100% above average to prevent the gap from widening disproportionately with `N` (see [04](04-exemples-et-simulations.md)). |
| Creator cannot self-award points | Creator no longer inputs points; organizer reward derives purely from formula, paid out starting at 3 attendees. |
| Reproducibility | A formula version (`formula_version`) is stored alongside each credit record: updating the formula does not corrupt history. |
| No retroactivity | Previously finished events retain their legacy credited points. |

## 4. Why a Formula Rather Than a Static Table

A static lookup table (such as 100, 200, 500 points) cannot account for real event dynamics. The formula introduces two distinct incentives:

- **Fill rate**: the factor `(1 + N/beta)` doubles the prize pool of a fully booked event compared to a largely empty one.
- **Effort scale**: `alpha` scales with duration. A weekend activity earns 4x a 1-hour session.

## 5. Out of Scope

- Physical or monetary rewards.
- Historical retroactive points recalculation.
- Advanced automated fraud detection (see risks in [10](10-plan-de-livraison-et-risques.md)).
