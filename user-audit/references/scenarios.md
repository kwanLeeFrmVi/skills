# Writing scenarios

## Template

```text
Person:   who they are, how well they know the subject and technology
Facts:    exact names, amounts, dates, quantities, as they would know them
Today:    the date, and the device or environment
Outcome:  what they want to be true at the end, in their words
Unknown:  something the product may ask that they do not know
```

## Choosing facts

List how the subject varies in real life before looking at the product. Then give
each scenario one or two facts that a simple design would forget:

- **Cycles:** weekly, fortnightly, quarterly, yearly, irregular, one-off
- **Time:** started in the past, starts later, last day of the month, year end,
  another time zone
- **Amounts:** zero, very large, cents, another currency or unit
- **Unknowns:** does not know a value the form asks for, or has only an estimate
- **People:** shared ownership, acting for someone else, a name that breaks the format
- **Change:** made a mistake, circumstances changed, wants to undo or leave

Across the set, vary these too:

- **Way in:** menu, search, help or assistant, a link from outside
- **State:** brand new, a lot of data, just after adding something, returning later
- **Ability:** keyboard only, large text, second language, small screen, slow network

Keep facts plausible. A rare case nobody has is noise.

## Examples

Bad: "Test the Add loan form with valid data." It names the feature, and the
tester will supply whatever fits.

Good (finance): "You owe Northway Loans $15,347 at 13.99%. You pay $167 every
second Friday, next on 15 January, and have since March 2025. Today is 31
December. Get this loan tracked and find out when it will be paid off."

Good (booking): "Two adults and a baby, arriving after midnight on the 3rd. You
need a cot and do not know the flight number yet. Book somewhere you can get into."

Good (CLI): "You have 40 CSV exports, some with semicolons and one empty. You
want one clean file, and to be sure no rows were lost."
