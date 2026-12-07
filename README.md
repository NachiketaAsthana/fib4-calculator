# FIB-4 Calculator

A simple web calculator for the **FIB-4 index**, a score that estimates the risk of advanced liver fibrosis from four routine values.

**Use it here:** https://nachiketaasthana.github.io/fib4-calculator/

> For educational use only. Not a substitute for clinical judgement.

---

## How to use it

1. Enter the four values:

   | Input | Unit | Example |
   |---|---|---|
   | Age | years | 52 |
   | AST | U/L | 40 |
   | ALT | U/L | 35 |
   | Platelet count | ×10⁹/L (same number as ×10³/µL) | 210 |

2. Press **Calculate** (or press Enter in any box).
3. Read the score and the colour-coded result. Press **Clear** to start again.

It works on phones and computers, and nothing you type leaves your device: the calculation runs entirely in your browser.

---

## The formula

```
FIB-4 = (Age × AST) / (Platelets × √ALT)
```

The score is rounded to 2 decimal places. The risk band is decided from the **rounded** score, so the label always matches the number on screen (a displayed 1.30 is never labelled "low").

## Interpretation

| Age | 🟢 Low risk | 🟠 Indeterminate | 🔴 High risk |
|---|---|---|---|
| 35–64 | below 1.30 | 1.30 – 2.67 | above 2.67 |
| 65 and over | below 2.0 | 2.0 – 2.67 | above 2.67 |
| under 35 | standard 35–64 cut-offs, with a warning that FIB-4 is less reliable in this age group | | |

An indeterminate result suggests further assessment (for example, elastography) may be needed.

---

## Input checks

The calculator checks the values before it gives a score.

**These stop the calculation** (red message under the box):

| Problem | Message |
|---|---|
| Box left empty | "Please enter …" |
| Not a number | "… must be a number." |
| Zero | "… cannot be zero." |
| Negative | "… cannot be negative." |
| Age over 120 | "Please check the age; it looks too high." |
| Platelets over 1500 | "This looks like a count per µL. Please enter in ×10⁹/L (e.g. 250000/µL = 250)." |

**These still give a score, with an amber "please check" note** (under the box and in the result):

| Value | Why it is flagged |
|---|---|
| Age under 18 | Unusual for FIB-4 |
| AST over 5000 U/L | Unusually high; possible typo |
| ALT over 5000 U/L | Unusually high; possible typo |
| Platelets under 10 ×10⁹/L | Very low; the report may be in lakhs/cumm (multiply by 100, e.g. 2.5 lakhs = 250) |

The limits themselves (platelets of exactly 10 or 1500, AST/ALT of exactly 5000, age exactly 18) are accepted without a note.

---

## How the code is organised

Everything is in one file, [`index.html`](index.html), with no frameworks or libraries. It has three parts:

| Part | What it does |
|---|---|
| **HTML** (inside `<body>`) | The page content: the four labelled input boxes, the Calculate and Clear buttons, the hidden result box, the "About FIB-4" section and the footer. |
| **CSS** (inside `<style>`) | The look: colours are defined once at the top (`:root`), the layout is a centred card that fits phone screens, and `.result.low` / `.mid` / `.high` give the green / amber / red result box. |
| **JavaScript** (inside `<script>`) | The behaviour, in numbered sections described below. |

The JavaScript sections, in the order they appear:

1. **Find the parts of the page** the code needs, such as the input boxes and result box.
2. **`readField()`** checks one input box and shows a red error if the value can't be used.
   **2b. `checkPlausibility()`** adds the amber "please check" notes for unusual values; **`clearChecks()`** removes them.
3. **`calculateFib4()`** is the formula itself.
4. **`interpret()`** picks the age-appropriate lower cut-off (1.30, or 2.0 for age 65+) and returns the risk band.
5. **`calculate()`** runs when Calculate is pressed (or Enter): it checks every box, calculates, rounds, and fills in the result. It listens for a button *click* rather than a form *submit*, because some previewers block form submission.
6. **Clear button** empties the boxes and hides the result.

---

## Making changes

- To change a **cut-off**, edit `interpret()` (lower cut-offs) or `HIGH_CUTOFF` (upper cut-off) in `index.html`.
- To change a **check or its message**, edit `readField()` (checks that stop the calculation) or `checkPlausibility()` (amber notes).
- To change **colours**, edit the variables at the top of the `<style>` section.

The site is published with **GitHub Pages** from the `main` branch. Any change merged into `main` appears on the live site within a minute or two.

---

## References

- Sterling RK, et al. Development of a simple noninvasive index to predict significant fibrosis in patients with HIV/HCV coinfection. *Hepatology.* 2006;43(6):1317–1325. (Original FIB-4 description.)
- McPherson S, et al. Age as a confounding factor for the accurate non-invasive diagnosis of advanced NAFLD fibrosis. *Am J Gastroenterol.* 2017;112(5):740–751. (Basis for the 2.0 lower cut-off at age 65 and over.)
