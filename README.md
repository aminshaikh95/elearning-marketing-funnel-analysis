# E-Learning Marketing Analysis

A marketing analytics project that analyzes user behavior and conversion 
funnel performance for a simulated nursing e-learning platform (DACH market). 
The project covers three areas — funnel drop-off analysis, marketing channel 
comparison, and user behavior segmentation.

---

## What is a Conversion Funnel?

A conversion funnel tracks how users move from first visiting a platform 
all the way to becoming a paying customer. At each step some users drop off 
and never make it to the next stage. Understanding where and how many users 
drop off helps a business decide where to focus its marketing efforts.

This project simulates that funnel for a nursing e-learning platform and 
analyzes which channels and user behaviors lead to conversions.

---

## Dataset

**Source:** Simulated dataset based on e-learning industry benchmarks

- 1,000 users
- 5 marketing channels (Google Ads, Meta Ads, Organic, Email, Referral)
- Funnel stages: Visit → Sign Up → Trial → Paid
- Conversion rate: ~1% of visitors become paying users (industry standard)

---

## Project Walkthrough

### 1. Data Generation
A realistic dataset was simulated using industry benchmarks for e-learning 
conversion rates. Each user was assigned a marketing channel and tracked 
through the funnel stages. Conversion at each stage is dependent on the 
previous one — a user cannot pay without first starting a trial.

### 2. Conversion Funnel Analysis
The number of users at each funnel stage was counted and visualized. Key 
findings:
- Only 10% of visitors sign up
- 40% of those who sign up start a trial
- 30% of trial users convert to paid

### 3. Channel Performance
Users were grouped by their marketing channel and conversions were counted 
per channel. This shows which channels drive the most paying users and where 
marketing budget is best spent.

### 4. User Segmentation
Users were grouped into four behavioral segments based on how far they got 
in the funnel:
- **Just Visited** — never signed up
- **Signed Up Only** — signed up but never started a trial
- **Trial User** — started a trial but never paid
- **Paid User** — converted to a paying customer

---

### Key Takeaways

- The biggest drop-off happens between visiting and signing up — 90% of 
visitors leave without registering, which is where marketing efforts should 
focus first
- Email and Referral channels tend to convert better despite lower traffic 
volume, suggesting higher user intent from these sources
- The majority of users fall into the "Just Visited" segment, highlighting 
the challenge of moving users down the funnel

---

## Tools Used
```
Python
Pandas
Matplotlib
Google Colab
```
