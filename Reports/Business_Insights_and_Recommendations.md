## Business Insights & Recommendations

> Figures below come from the cleaned Swiggy restaurant data (148,455 listings) and the rider operations data (≈450,000 orders, 19,537 riders). Items marked *(target)* are planning assumptions to validate, not measured results.

---

### 1. Major Findings

**Restaurant supply side**

| Finding | Evidence |
|---|---|
| Menu supply is concentrated in a few cuisines | The top 10 cuisine combinations cover ~27% of all listings (40,349 of 148,455). North Indian, Chinese and Indian dominate; Bakery/Desserts and South Indian follow. |
| Real concentration is even higher | "Chinese,Indian" and "Indian,Chinese" are counted as separate cuisines, so the true share of Indian/Chinese food is larger than 27%. |
| Many outlets are repeat brands | 148,455 listings map to only 105,920 unique names, so ~29% of listings are additional outlets of an existing name. |
| Pricing is tightly clustered, budget-friendly | Median cost for two is ₹250, mean ₹266. 14,217 listings (9.6%) were above the ₹450 IQR cap. |
| Price does not buy quality | Cost vs. rating correlation is 0.066, essentially none. Premium pricing is not a rating driver. |
| Supply clusters in a few micro-markets | Largest areas are Bikaner, Noida, Indirapuram, Rohini, BTM / Indiranagar / Electronic City (Bengaluru), Kothrud (Pune), Vashi (Mumbai). |
| Top-rated cuisines are niche | Goan-Maharashtrian (4.9), Continental-Sweets (4.8), Andhra-Combo, Keto, Salads and Vietnamese (4.6–4.7) lead on rating, while mainstream cuisines do not. |

**Delivery operations side**

| Finding | Evidence |
|---|---|
| Last mile is the longest leg | Average first mile 1.23 km vs. last mile 2.97 km, so the last mile is ~2.4x the first and ~70% of a ~4.2 km trip. |
| Headline fulfilment is very high | Delivery success rate is 99.27% (delivered ÷ allotted). |
| Cancellations and reassignments are small but real | 5,218 orders (1.2%) were cancelled and 13,753 (3.1%) were reassigned to another rider. |
| Rider workload is heavily skewed | Average rider handled ~2,319 allotted orders, while the busiest rider handled 117,097 (~50x the average). Several riders sit between 80,000 and 117,000. |
| Rider base is experienced | Average lifetime order count is ~615 per rider. |
| Order-stage timestamps have gaps | 5,217 orders have no delivery time and 2,420 have no pickup time (about 1.2% and 0.5%). |

---

### 2. Why These Patterns Matter

- **Cuisine concentration = competition and sameness.** When ~1 in 4 listings is a variant of the same few cuisines, restaurants compete mainly on price, speed and discounts rather than variety. This lowers margins for partners and makes customers easy to lose.
- **No price-quality link means customers can't use price as a signal.** Discovery has to rely on ratings, reviews and curation. It also means a cheap restaurant can compete on quality, which is an opportunity for the platform.
- **Niche cuisines rating highest signals unmet demand.** Specialised, regional and health-oriented restaurants satisfy customers more, but there are few of them. Under-supplied categories are where growth and differentiation sit.
- **Last mile drives delivery time and cost.** Roughly 70% of the distance is the last mile, so route efficiency, batching and rider positioning there have the biggest effect on delivery time, food quality on arrival and cost per order.
- **A 99% success rate hides concentration risk.** If a small group of riders carries a disproportionate share of volume, the network is exposed to fatigue, churn and service drops when those riders are unavailable.
- **Reassignments and cancellations are expensive.** Each one adds wait time, extra rider cost and a worse customer experience, even at a ~4% combined rate across ~450,000 orders (about 19,000 orders).

---

### 3. Performance Gaps

1. **Workload imbalance.** Top riders handle ~50x the average load, while many riders have near-zero orders. Capacity is concentrated and under-used at the same time.
2. **Last-mile efficiency.** Long last-mile legs (~3 km average) stretch delivery times and make fulfilment sensitive to rider availability.
3. **Reassignment rate (~3.1%).** About 1 in 33 orders needed a second rider, pointing to allocation, acceptance or rider-availability issues.
4. **Cancellation rate (~1.2%).** Small in percentage, but large in absolute volume at this scale.
5. **Data completeness.** Missing pickup and delivery timestamps limit visibility into the real delivery journey (allocation → acceptance → pickup → drop).
6. **Supply gaps in high-rated niches.** Highly rated cuisines are rare, while saturated cuisines add little new value.
7. **Rating signal is weak.** Restaurant ratings are available for only ~41% of listings, and rating volume was lost in cleaning (see Data Notes), so quality can't be judged confidently for most restaurants.

---

### 4. Actionable Recommendations

| # | Recommendation | How | KPI to track |
|---|---|---|---|
| 1 | **Balance rider workload** | Cap daily allocations per rider; route new orders to under-used riders within the same zone; use incentives for off-peak slots instead of loading top riders. | Orders per rider (P90 / median ratio), rider churn |
| 2 | **Optimise the last mile** | Batch nearby drop-offs, pre-position riders near high-density clusters (Noida, Indirapuram, Rohini, BTM, Indiranagar, Kothrud), and review zones with the longest last-mile distances. | Avg last-mile km, order-to-delivery time |
| 3 | **Cut reassignments** | Analyse `reassignment_reason`, tighten allocation rules (distance + rider load + acceptance history), and add auto-fallback before the first rider times out. | Reassignment rate, allot-to-accept lag |
| 4 | **Reduce cancellations** | Show realistic ETAs, warn customers when pickup is delayed, and flag restaurants with repeated late handovers. | Cancellation rate, cancel-by-reason mix |
| 5 | **Diversify restaurant supply** | Onboard restaurants in high-rated, low-supply cuisines (regional, healthy, continental/Asian) in the biggest cities. | Share of listings outside top-10 cuisines, order share of niche cuisines |
| 6 | **Standardise cuisine tags** | Normalise cuisine strings (sort tags alphabetically) so "Chinese,Indian" and "Indian,Chinese" are one category. | Number of unique cuisine labels, search/filter quality |
| 7 | **Promote on quality, not price** | Feature restaurants by rating and reliability rather than low cost; use rating-based badges. | Click-through and conversion of featured restaurants |
| 8 | **Fix data capture** | Make pickup and delivery timestamps mandatory in the rider app and log `rating_count`. | % orders with complete timestamps |

---

### 5. Expected Business Impact

> These are *(target)* ranges to size the opportunity. Validate each against your own baseline before reporting them as outcomes.

| Lever | Expected effect | Why |
|---|---|---|
| Rider load balancing | Lower rider churn and fewer service drops at peak *(target: top-rider load ≤ 5x median)* | Reduces dependence on a handful of riders |
| Last-mile optimisation | Shorter average delivery time and lower cost per delivery *(target: 5–10% reduction in last-mile distance or time)* | Last mile is ~70% of trip distance |
| Reassignment and cancellation reduction | Fewer wasted rider trips and better customer ratings *(target: reassignments from ~3.1% toward ~2%, cancellations from ~1.2% toward ~1%)* | Each avoided event saves rider time and protects repeat orders |
| Supply diversification | Higher average order value and retention in under-served cuisines | Niche cuisines already earn the best ratings |
| Quality-based discovery | Higher conversion and rating-led trust | Price is not a quality signal (r = 0.066) |
| Better data capture | Faster root-cause analysis of delays | Enables stage-level SLA tracking |

**Sizing example (illustrative):** at ~450,000 orders, cutting reassignments by one percentage point avoids about 4,500 re-dispatches, and cutting cancellations by 0.2 points saves about 900 lost orders. Multiply by your average rider cost and order value to convert this into rupees.

---

### 6. Data Notes & Limitations

Please read these before presenting the numbers; they affect how firmly each insight can be stated.

- **Ratings were median-filled.** Only 61,441 of 148,541 listings (~41%) had a rating; the remaining ~59% were filled with the median. This pulls the cost-vs-rating and cuisine-rating results toward the middle. Re-run them on rated listings only.
- **`rating_count` is empty after cleaning.** Values like "50+ ratings" and "Too Few Ratings" were converted with `pd.to_numeric`, which turned all of them into NaN. The top-rated restaurants and cuisines (5.0 / 4.9) may rest on very few ratings; add a minimum-ratings filter once this is parsed.
- **Cost was capped at ₹450** (14,217 rows clipped), so the maximum of 450 and the mean are partly artefacts of the cap.
- **Rider order columns were modified.** About 16,000 `alloted_orders` and 15,500 `delivered_orders` values above 300 were replaced with the median, and missing values were set to 0, before the IQR clipping. The 99.27% success rate and the workload figures are therefore approximate. Confirm what these columns mean (per-order snapshot vs. rider total) before treating the totals as order counts.
- **Location analysis** by full `address` is not meaningful because each address is almost unique; use city or area instead.
- **Delivery time was not measured.** The notebook plots distance against `session_time`, not against delivery time. Compute order-to-delivery, allot-to-accept and pickup wait times from the timestamps for stronger SLA conclusions.
