# Amer Karim - Kinematics Solver

Uniformly accelerated motion for the Thanawiya physics chapter. Give any three of u, v, a, t and s and
the solver finds the other two, showing the equation each one came from. Every number on the page comes
from `lib.js`, the file the test suite runs.

The page is Arabic throughout: heading, labels, hints, the step captions and every refusal message.
Only the quantity symbols (u, v, a, t, s), the equations and the units stay Latin, each inside a
left-to-right span so a number and its unit never come apart in the right-to-left layout.

Built by **Amer Karim**.

- Live page: https://amerkarim8.github.io/Amer-Karim-Kinematics-Solver/
- Source: https://github.com/amerkarim8/Amer-Karim-Kinematics-Solver

## The five relations

```
v = u + a t
s = (u + v) t / 2
s = u t + a t² / 2
v² = u² + 2 a s
s = v t − a t² / 2
```

## Worked examples the tests assert

- **From rest, a = 9.8 m/s², t = 3 s:** v = **29.4 m/s**, s = **44.1 m**.
- **u = 10, v = 30, t = 4:** s = **80 m**, a = **5 m/s²**.
- **Braking from 20 m/s at −5 m/s² until it stops:** t = **4 s**, s = **40 m**.
- **s = 100 m from rest at 2 m/s²:** t = **10 s**, v = **20 m/s**.
- **u = 0, a = 2, s = 100:** v = **20 m/s** (the positive root is taken, and the page says so).

The same three values reached by different routes give the same answer: (u, v, t), (u, a, v) and
(u, s, v) all land on s = 80 m, a = 5 m/s² and t = 4 s, which the tests assert.

## What the tests also check

- Each step records the equation it used, so the page can show the working.
- **Four given values must agree.** u = 0, a = 2, t = 3, v = 6 is consistent; the same with v = 7 is
  reported as inconsistent instead of silently picking some of them.
- Refusals: fewer than three values, a non-number, a negative time, and an impossible square root
  (u² + 2as < 0).
- 200 seeded random (u, a, t) triples where every solved value is substituted back into all five
  relations.

This repo needed no bug fix in the library: the suite passed against the shipped code.

## Tests

```bash
npm test          # node --test, 9 groups
```

## Layout

```
index.html   the page: five inputs, the solved values and the working
lib.js       the solver (browser global Kin, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- One dimension, constant acceleration only.
- When a square root is needed the positive root is taken and the page says so; a negative direction
  has to be read from the sign of u and a.
- When s, u and a are given, the smallest non-negative time is chosen and any other root is mentioned.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).