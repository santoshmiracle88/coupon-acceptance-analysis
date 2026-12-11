# Will the Customer Accept the Coupon?

**Short answer:** drivers accept coupons for places they *already go to*. Habit matters far more than age or gender, and good timing adds a lot on top.

Drivers in a survey were shown a coupon on their phone (bar, coffee house, take-away or restaurant) and asked if they would accept it. I compared drivers who accepted with those who did not.

- **Full analysis:** [notebooks/coupon_acceptance_analysis.ipynb](notebooks/coupon_acceptance_analysis.ipynb)
- **Data:** [data/coupons.csv](data/coupons.csv) (12,610 scenarios after cleaning; source: UCI Machine Learning Repository)

## Key findings

- **Overall,** 57% of coupons were accepted. Take-away (73%) and cheap restaurants (71%) do best. Bars (41%) do worst.
- **Bar coupons:** regular bar-goers (more than once a month) accept about **69%**, against about **29%** for everyone else. Age, passengers and occupation made little difference.
- **Coffee house coupons (my own deep-dive):** I picked this group because it is the largest (about 4,000 scenarios) and the closest to a coin flip (50%). Only 19% of people who never visit coffee houses accept, against **65-69%** of those who visit at least monthly. A statistical test (chi-square) confirms this gap is real, not chance, and that habit is the strongest factor of all those tested.
- **Timing matters too (coffee):** acceptance is higher at 10AM and 2PM (64% and 55%) than in the evening (about 41%). A one-day coupon (58%) beats a two-hour one (43%).
- **Combined:** a regular coffee-house visitor offered a one-day coupon at 10AM or 2PM accepts about **81%** of the time.

![Bar coupons](images/02_bar_groups.png)

![Coffee coupons](images/05_coffee_segments.png)

## Recommendations

1. Send coupons to people who already use that kind of place.
2. For coffee, send in late morning or early afternoon, not in the evening or rush hour.
3. Prefer a one-day expiry to a two-hour expiry.
4. Do not rely on age, gender or marital status. They were weak signals.

## Limits and next steps

- The data is a **survey of imagined situations**, not real coupon use, and it shows links, not causes.
- Next: repeat for take-away and restaurant coupons, build a simple prediction model, and test the ideas with a real A/B test.
