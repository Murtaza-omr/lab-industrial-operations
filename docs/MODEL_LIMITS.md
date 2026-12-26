# Model limits — LAB 31 Industrial Engineering & Operations Research Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

**ملخص عربي: تعليمي فقط، النماذج التقريبية موسومة داخل الصفحة، وليس اعتماد إنتاج أو جودة أو سلامة أو استثمار.
Educational only: not production, quality, safety or investment certification.**

## 1 — M/M/c queues
Poisson arrivals, exponential service, c parallel servers, unlimited queue, steady state requires ρ<1. Allen–Cunneen Wq scaling by (Ca²+Cs²)/2 is a **labelled approximation**, not an exact G/G/c result. No priorities, abandonment, finite capacity or time-varying arrivals.

## 2 — Inventory
EOQ assumes constant demand, instant replenishment, no quantity discounts, no stockouts. Safety stock assumes independent normal daily demand and fixed lead time; a year is 365 days. EPQ requires production rate p>demand D. Newsvendor is single-period with normal demand and linear underage/overage costs.

## 3 — SPC
Cp/Cpk/ppm/yield assume a stable process, known σ and normal distribution. p-chart limits are a **labelled normal approximation** clipped to [0,1]. ARL₀=370.4 is the two-sided 3σ false-alarm value for independent subgroups. Cpk alone never proves stability or quality certification.

## 4 — Line balancing & OEE
Balance efficiency and capacity assume a **labelled balanced load** (work spread evenly, respecting the longest task); precedence and indivisible tasks can make real assignment worse. OEE performance above 100% flags inconsistent ideal cycle time or counts.

## 5 — Linear programming
Two variables, two ≤ constraints, all coefficients and right-hand sides non-negative, fractional solutions allowed (not integer programming). Unboundedness and multiple optima are detected within this form only.

## 6 — CSV forecasting
Strict parsing: exact `period,demand` header, consecutive non-negative integer periods (equally spaced, step 1), non-negative demand in a safe range, 5–5000 rows, exactly two columns, no blanks; file import capped at 1 MB. One-step errors are scored on a **common window** (from the 4th row) for every method so RMSE ranking is like-for-like; linear trend uses an **expanding window** for one-step pairs and a full-sample fit only for the next forecast. Negative raw next forecasts are clamped to 0 with a warning. MAPE excludes zero-demand periods. The default sample is **synthetic and labelled**. Forecasts do not guarantee the future; raw CSV stays on the user's device.
