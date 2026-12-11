# Will the Customer Accept the Coupon?

**In one line:** drivers accept coupons for places they *already go to*. Habit predicts acceptance far better than age, gender or family status, and good timing adds a lot on top.

This project looks at a survey in which drivers were shown a coupon on their phone (bar, coffee house, take-away or restaurant) and asked whether they would accept it. The goal is to describe how drivers who **accept** differ from drivers who **ignore** the coupon.

- **Full analysis (code, charts, statistics):** [notebooks/coupon_acceptance_analysis.ipynb](notebooks/coupon_acceptance_analysis.ipynb)
- **Data:** [data/coupons.csv](data/coupons.csv) (12,684 survey scenarios from the UCI Machine Learning Repository, "In-Vehicle Coupon Recommendation")

## The data in brief

Each row is one imagined driving situation: where the driver is going, the time, the weather, who is in the car, the type of coupon and how long it lasts, plus facts about the driver (age, income, how often they visit bars and coffee houses, and so on). The answer is *accepted* or *not accepted*.

After removing 74 repeated rows and three unusable columns, **12,610 scenarios** remain. Overall, **57%** of coupons were accepted.

## What we found

### 1. Some coupons are accepted much more than others

![Coupon types](images/01_coupon_types.png)

Take-away (73%) and cheap-restaurant (71%) coupons are accepted most. Coffee house coupons are close to a coin flip (50%). Bar (41%) and expensive-restaurant (44%) coupons are accepted least.

### 2. Bar coupons: it is about habit, not age

![Bar coupons by driver group](images/02_bar_groups.png)

- Drivers who go to a bar **more than 3 times a month** accept **77%** of bar coupons. Drivers who go 3 times a month or fewer accept **37%**.
- Drivers who go to bars more than once a month accept about **70%**, whether they are over 25 or under 30, and almost whoever is in the car.
- Among regular bar-goers, age made almost no difference (70% for over 25, 67% for 25 and younger).
- Drivers on a lower income who often eat at cheap restaurants are **not** especially interested in bar coupons (46%).

### 3. Coffee house coupons: who you send it to matters most

I looked in detail at coffee house coupons, the biggest group in the survey (about 4,000 scenarios) and the one where the outcome is hardest to call.

![Coffee house acceptance by habit](images/03_coffee_habit.png)

- People who **never** go to coffee houses accept only **19%**.
- People who go **less than once a month** accept **48%**.
- People who go **once a month or more** accept **65-69%**.

Of everything tested, a driver's own coffee-house habit was by far the strongest link to accepting. A statistical test confirms that the differences are real and not just chance.

### 4. Coffee house coupons: when and how you send it also matters

![Coffee house acceptance by situation](images/04_coffee_situation.png)

- **Time of day:** best at **10AM (64%)** and **2PM (55%)**. Weakest in the evening (6PM, 41%; 10PM, 42%) and on the morning commute (7AM, 45%).
- **How long the coupon lasts:** a **one-day** coupon is accepted **58%** of the time, a **two-hour** coupon only **43%**.
- **Who is in the car:** with **friends (60%)** or a **partner (57%)**, drivers accept more than when **alone (44%)**.
- **Destination:** drivers with **no urgent place to be (58%)** accept more than drivers heading home (36%).
- **Little or no link:** gender, marital status, having children and weather.

Some of these overlap in the survey. For example, every 7AM scenario is a commute to work with the driver alone. So treat time, destination and passenger as describing similar situations rather than as completely separate reasons.

### 5. The effects add up

![Best and worst audiences for coffee coupons](images/05_coffee_segments.png)

A regular coffee-house visitor who receives a **one-day coupon at 10AM or 2PM** accepts about **81%** of the time. A driver who never visits coffee houses accepts only **19%**, however well the coupon is timed.

## Recommendations

1. **Send coupons to people who already use that kind of place.** A coupon for someone who never goes to coffee houses (19%) or rarely goes to bars is mostly wasted.
2. **Time it for a relaxed moment.** For coffee, late morning and early afternoon work best. Avoid the rush-hour commute and the evening.
3. **Give people time.** A one-day coupon beats a two-hour coupon.
4. **Do not rely on age, gender or marital status.** They were weak guides in this data. A person's habits and the situation they are in are much better signals.

## Things to keep in mind

- This is a **survey of imagined situations**, not real coupon use. Real drivers may behave differently.
- The results show **links, not causes**. People who like coffee probably say yes to coffee coupons simply because they like coffee.
- Some groups are small. For example, only 199 bar scenarios involve drivers who go to a bar more than 3 times a month, so those percentages are less certain than the gap itself.

## Suggested next steps

- Repeat the analysis for take-away and restaurant coupons.
- Build a simple prediction model (for example logistic regression) that combines all the factors and ranks which matter most.
- Test the recommendations with a real A/B test: send two versions of a coupon and compare how many are used.

## Repository contents

```
coupon-acceptance-analysis/
├── README.md                  <- this report
├── data/coupons.csv           <- survey data (UCI)
├── images/                    <- charts used in this report
└── notebooks/
    └── coupon_acceptance_analysis.ipynb   <- full analysis
```

To rerun the analysis: install `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy` and Jupyter, then open the notebook from the `notebooks/` folder.
