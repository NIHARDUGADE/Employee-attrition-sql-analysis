# HR Attrition SQL Analysis 

*A SQL‑first deep dive into IBM HR Analytics attrition data, powered by pandas & SQLite.*

> Understanding why employees leave and what we can do about it

---

## 1 · Project snapshot

|               | Details                                                            |
| ------------- | ------------------------------------------------------------------ |
| **Dataset**   | *IBM HR Analytics – Employee Attrition & Performance* (1 470 rows) |
| **Focus**     | SQL‑driven exploration of churn patterns and root causes           |
| **Stack**     | Python · pandas · SQLite         |


## 2 · Why this matters

High attrition hits productivity, recruitment costs and team morale. By quantifying *who* leaves and *why*, HR can target retention spend where it moves the needle instead of guessing.




## 3 · What you’ll see

### Core queries

* Overall attrition %
* Breakdowns by **Gender**, **Department**, **Age band**, **Job‑Level & Income**, **Years at Company**
* Three deep‑dives:

  1. 50 + employees vs 40‑49 → overtime effect
  2. High‑earners (> \$15 k) who still quit → OT + low satisfaction
  3. < 5 yr tenure churn → role, work‑life balance & environment

### Eye‑openers

| Finding                                                   | Why it’s actionable                             |
| --------------------------------------------------------- | ----------------------------------------------- |
| OT pushes quit‑rate above 30 % in every demographic       | Cap overtime or rotate shifts to cut churn fast |
| 50‑somethings stay—unless they work OT (29 % vs 9 %)      | Offer reduced‑hour or mentor tracks             |
| \$15 k+ earners still walk when OT + low job satisfaction | Pay isn’t a silver bullet; invest in WLB        |
| New Sales Reps & HR Assistants churn at 35–40 %           | Tighten onboarding & realistic role previews    |



### Author

Nihar Dugade 
