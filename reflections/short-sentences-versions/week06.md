# Week 6 Portfolio (Short Version)

This week, I reviewed a short code sample by hand to measure its cyclomatic complexity and judge its maintainability. I also compared the defect density of two systems and explained why the numbers can mislead.


## TASK 1 — Manual Code Walkthrough

### Annotated code sample
Each decision point is marked as `// D1` to `// D10`. A plain `else` is not a decision point.

```java
public double calcShip(double wt, String dest, boolean p, int q) {
    double c = 0;
    if (dest.equals("LOCAL")) {                 // D1
        if (wt < 1) {                           // D2
            c = 2.50;
        } else if (wt < 5) {                    // D3
            c = 4.00;
        } else {
            c = 4.00 + (wt - 5) * 0.50;
        }
    } else if (dest.equals("NATIONAL")) {       // D4
        if (wt < 1) {                           // D5
            c = 5.00;
        } else if (wt < 5) {                    // D6
            c = 8.00;
        } else {
            c = 8.00 + (wt - 5) * 1.00;
        }
    } else {                                    // international (default)
        if (wt < 1) {                           // D7
            c = 12.00;
        } else if (wt < 5) {                    // D8
            c = 20.00;
        } else {
            c = 20.00 + (wt - 5) * 2.50;
        }
    }
    if (p) {                                    // D9
        c = c * 0.5;
    }
    if (q > 10) {                               // D10
        c = c * 0.9;
    }
    return c;
}
```

### Cyclomatic complexity
- Decision points: 2 (destination) + 6 (weight tiers) + 2 (discounts) = **10**
- Cyclomatic complexity = 10 + 1 = **11**
- This **crosses McCabe's threshold of 10**, so the method has 11 independent paths and should be split or simplified.

### Maintainability concerns
1. **Duplicated logic:** The same "three weight tiers" pattern is repeated for each destination. Only the numbers change. A rate table (destination → prices) would remove most of the `if` statements.
2. **Unclear naming:** `calcShip`, `wt`, `dest`, `p`, `q` and `c` give no clear meaning. Names such as `weightKg`, `isPremiumMember` and `quantity` would be easier to read.
3. **Magic numbers:** Prices and limits (2.50, 5, 0.9, 10) are hard-coded. They should be named constants or stored in configuration.
4. **No input validation:** A negative weight is accepted, and a `null` destination causes a `NullPointerException`.
5. **Silent default:** Any unknown destination, even a typo such as `"local"`, is charged as international.
6. **`double` for money:** This can cause rounding errors. `BigDecimal` is safer.

### Measurable vs. human judgement
| Concern | Measurable internal attribute? | How |
| -- | -- | -- |
| Complexity | Yes | Cyclomatic complexity = 11; nesting depth = 2 |
| Size | Yes | Lines of code; 4 parameters |
| Duplication | Yes | A clone-detection tool can find repeated blocks |
| Magic numbers | Yes | A static-analysis rule can count them |
| Unclear naming | No, needs judgement | A tool can check name length, but not whether a name is meaningful |
| Silent default for unknown destination | No, needs judgement | Only someone who knows the business rules can say if it is wrong |
| Missing validation / `double` for money | Partly | Some linters warn about it, but a person must decide the right behaviour |


## TASK 2 — Defect Density

### Calculations
Defect density = known defects / size (KLOC)

- **System A:** 45 / 30 KLOC = **1.5 defects per KLOC**
- **System B:** 15 / 6 KLOC = **2.5 defects per KLOC**

System A looks better, because it has fewer defects per thousand lines of code.

### Why the comparison may be unfair
1. **"Known" defects depend on testing and use.** If System A has been tested less or has fewer users, many of its defects may simply not be found yet.
2. **KLOC is not a fair size measure.** Different languages and coding styles produce very different line counts for the same functionality. A verbose system looks "bigger" and so gets a lower density.
3. **Defects are not weighted by severity.** System B's 15 defects might all be minor, while some of System A's 45 could be critical.

### Comparison with the lecture evidence
> ⚠️ Note: please check these figures against the Week 6 lecture slides. I used the values that are commonly cited in the literature.

| | Defect density | vs. USA/Europe average (about 5–10 per KLOC) | vs. "good" level (below 2 per KLOC) |
| -- | -- | -- | -- |
| System A | 1.5 | Much better than average | Meets the good level |
| System B | 2.5 | Better than average | Slightly above the good level |

So both systems look better than the average, but only System A reaches the "good" level. However, because of the three problems above, these numbers alone are not enough to say that System A has higher quality.
