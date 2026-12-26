# Logic Explanation

## 1. Project Objective
To specify the logic of a simulated digital controller
using the supplied practice data.

## 2. Inputs
- reset
- enable
- input_a
- input_b

## 3. Output
- expected_output

## 4. Proposed Boolean Expression
Y = NOT reset AND enable AND input_a AND input_b

## 5. Working
The output is 1 when reset is 0,
enable is 1, input_a is 1, and input_b is 1.

For the other supplied valid input combinations,
the output is 0.

## 6. Limitations
The Boolean expression is inferred from the supplied
practice data and requires confirmation.
Missing-input and invalid-input behavior is not specified.