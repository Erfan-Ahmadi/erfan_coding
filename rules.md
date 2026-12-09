# Coding rules

Unsorted for now. Grouped once themes show up.

## No magic numbers

Every number in code needs to be reasoned about and explained, either in a comment or
in a variable with an explanatory name.

Example: `if (distance < 1e-3)` becomes `if (distance < MinimumSpacing)`, with a comment on `MinimumSpacing` saying why it has that value.

## Reasoned epsilons

Error-aware code should use epsilons that are reasoned about based on the datasets, and
should say why a relative or an absolute epsilon was chosen.
