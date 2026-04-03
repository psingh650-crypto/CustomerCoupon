# Coupon Acceptance Analysis

## Objective
The goal of this analysis was to understand when customers are more likely to accept coupons and what factors affect their decisions.


## About the Data
The dataset has different types of information like:
- Customer details (age, income, education, etc.)
- Situation (time of day, weather, temperature, who they are traveling with)
- Behavior (how often they go to bars or restaurants)
- Coupon details (type of coupon, expiration time)

The main thing we are trying to predict is:
- `Y = 1` : customer accepted the coupon  
- `Y = 0` : customer did not accept it  

---

## What I Found

### 1. Context seems more important than demographics
At first I thought things like age or income would matter a lot, but they didn’t seem to have a strong impact.

Instead, things like:
- Time of day  
- Type of coupon  
- Expiration  

seem to matter more.

---

### 2. Coupon type and time of day are connected
Some patterns I noticed:

- Coffee coupons are accepted more in the morning  
- Bar coupons are accepted more in the evening  
- Restaurant coupons are somewhere in between  

So it looks like people respond more when the coupon matches what they might want at that time.

---

### 3. Expiration time affects behavior
Coupons that expire sooner seem to get accepted more often.

My guess is that people feel some urgency and don’t want to miss out.

---

### 4. Who the person is with matters
- People with passangers or partners seem more likely to accept coupons  
- People with kids seem less likely (especially for bar coupons)

So the situation they are in affects the decision.

---

### 5. Past behavior is useful
People who already go to bars or restaurants more often are more likely to accept similar coupons.

This makes sense because they already have that habit.

---

### 6. Temperature and weather were confusing
I tried to analyze temperature, but it didn’t show a clear pattern by itself.

It might matter only when combined with other things like time or activity.

---

## Things I Did Wrong / Learned

- I initially looked at histograms and thought they showed correlation, but they don’t  
- I tried creating custom filters, but they felt random and not very reliable 
- I replaced some missing values with 0, which might have changed the meaning of the data  
- I was looking at counts instead of percentages in some cases, which was misleading  

---

## Better Ways I Tried Later

- Used `groupby().mean()` to see acceptance rates instead of raw counts  
- Used pivot tables to compare things like coupon type vs time  
- Tried plotting both counts and acceptance together  

This gave more useful insights.
