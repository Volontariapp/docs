# 03 - Formula

## 1. Parameters

| Symbol | Definition | Source |
| :--- | :--- | :--- |
| `N` | Number of validated **confirmed attendees** | Non-null `checked_in_at`, see [05](05-modele-de-donnees-et-checkin.md) |
| `beta` | Maximum capacity (`maxParticipants`, must be `>= 1`) | `events.maxParticipants` |
| `alpha` | Duration scaling factor | Tier table below |
| `i` | Registration rank among confirmed attendees (1 to `N`), ordered by ascending `registered_at` | `registered_at` |
| `e` | Power decay exponent, fixed at 0.3 | Versioned constant (see [04](04-exemples-et-simulations.md), section 3) |
| `MIN_ATTENDEES_FOR_ORGANIZER_POINTS` | Attendee threshold required to award organizer reward, fixed at 3 (Sybil defense) | `@volontariapp/shared` constant |

## 2. Duration Tiers (`alpha`)

Duration is derived as `endAt - startAt`. Free-form durations available in form (0.5 to 720 h) are guaranteed to match a tier.

| Duration | `alpha` | Typical Use Case |
| :--- | :--- | :--- |
| `<= 2 h` | 1.0 | Workshop / short activity |
| `<= 4 h` | 1.5 | Half-day event |
| `<= 24 h` | 2.5 | Full-day event |
| `> 24 h` | 4.0 | Multi-day / weekend event |

> [!WARNING]
> An 8-hour day and a 24-hour event share the same `alpha` factor, and a 30-day event shares the same tier as a 2-day weekend. If this causes discrepancies, cap the maximum duration or introduce additional tiers.

## 3. Organizer Reward

```text
P_creator = round( 150 * alpha * (1 + N / beta) )   if N >= 3
P_creator = 0                                       if N < 3
```

The 3-attendee threshold (`MIN_ATTENDEES_FOR_ORGANIZER_POINTS`) prevents an organizer from harvesting points with one or two dummy/colluding accounts (see [10](10-plan-de-livraison-et-risques.md)).

## 4. Prize Pool and Participant Points

```text
P   = N * 100 * alpha * (1 + N / beta)
w_i = 1 / i^e
C   = 2 * P / N                      (cap: +100% above average)
```

Iterative water-filling redistribution:

1. Initial share for each rank is `P * w_i / S`, where `S` is the sum of weights `w_k`.
2. Any share exceeding ceiling `C` is clamped to `C`.
3. The remaining surplus is redistributed proportionally across uncapped ranks based on their weights `w_i`.
4. Steps 2 and 3 repeat iteratively until no share exceeds `C`.
5. Exact integer values are resolved using largest remainder rounding (section 5).

The resulting distribution is monotonically non-increasing: rank 1 receives greater than or equal to rank 2, and so forth. Multiple early ranks may share equal points at the ceiling (in the Festival simulation, ranks 1 through 6 each receive 1,600). The cap applies to **every** rank, not exclusively rank 1 ([04](04-exemples-et-simulations.md), section 3).

The average participant share is `100 * alpha * (1 + N/beta)`, ranging between 100 (sparse fill, 1 hour) and 800 (full capacity, weekend).

## 5. Rounding

Standard rounding causes the sum of individual shares `P_i` to deviate from `P` (up to a 4-point discrepancy at N=200). Selected method: largest remainder method applied to pre-capped fractional values (floor integers, then allocate remaining points to ranks with highest decimal remainders, breaking ties in favor of earlier rank). The sum equals exactly `P`, guaranteeing auditability.

## 6. Edge Cases

| Scenario | Enforced Rule |
| :--- | :--- |
| `N = 0` | Zero points awarded to attendees and creator. |
| `N = 1` | Single attendee receives entire prize pool `P` (120 for 1h, `beta = 5`). Creator receives 0 (below 3-attendee threshold). |
| `N = 2` | The two attendees divide `P`. Creator receives 0 (below 3-attendee threshold). |
| `N >= 3` | Creator receives calculated bonus. |
| Shares hit ceiling | Multiple early ranks can tie at `2 * P / N` (Festival: ranks 1 through 6). |
| `beta` absent or 0 (legacy events) | `N/beta` defaults to 0. |
| `N > beta` (capacity unenforced, see [01](01-etat-des-lieux.md)) | `N/beta` clamped to 1, to bound `P`. |
| Deregistration prior to event end | Participant is no longer present; subsequent registrants shift up in order. |
| Cancelled event | Zero points computed: `event.finished` is not emitted. |
| Organizer also holds a `PARTICIPATE` edge | Receives only the creator bonus, never participant points. |
| Checked in but event not marked finished | Zero points awarded until event status reaches `FINISHED`. |
| Replaying `event.finished` | Zero duplicates: ledger enforces idempotency on composite key `(event_id, user_id)`. |

## 7. Formula Versioning

Every credit record persists `formula_version`. Active version is `1`: nothing was deployed under earlier revisions, meaning the ceiling and 3-attendee threshold are integral to version 1. Adjusting `e`, ceiling factor, organizer threshold, `alpha` tier lookup, or rounding mechanism will increment `formula_version`. Existing credit ledger records are never recomputed.
