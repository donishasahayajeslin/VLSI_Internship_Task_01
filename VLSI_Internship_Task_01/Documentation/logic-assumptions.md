# Logic and Timing Assumptions

## Reset Assumption
Reset is treated as an active-high reset.
When reset = 1, output = 0.
When reset = 0, normal logic operation is allowed.

## Enable Assumption
When enable = 0, output = 0.
When enable = 1, the input conditions are evaluated.

## Clock Assumption
The supplied dataset does not specify clock behavior.
For this initial specification, the logic is treated as
combinational. No clock-triggered behavior is assumed.

## Proposed Logic
Y = NOT reset AND enable AND input_a AND input_b

## Limitation
This logic is inferred from the supplied practice data.
It requires confirmation if a different controller
specification is intended.
