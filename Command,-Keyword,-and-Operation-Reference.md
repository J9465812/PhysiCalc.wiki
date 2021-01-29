## Commands

Commands can be typed individually. They perform functions other than simply evaluating expressions.

Command | Description | Example | output
--- | --- | --- | ---
list `labels\|constants\|units` | Lists the specifies things including their values/descriptions. | list values | 
`label` is `expression` | Evaluates `expression` and stores the value under `label`. Also prints out the result. | flux is 3T | 3.0±0.0 T
clear `label` | Removes the value associated with `label` if it exists. | clear flux | Deleted Value.
`expression` in `units` | Evaluates `expression` and prints the result converted into `units` | 1m/s in mi/hr | 2.2369362920544025±0.0 mi/hr
lock `label` to `expression` | Stores `expression` under `label`. Whenever `label` is used, it is replaced with `expression`. | lock area to width height * | Lock set successfully.

## Keywords

Keywords represent values in expressions alongside labels.

Keyword | Value
--- | ---
`ans` | Represents the last value returned by a command. This is usually, but not always, the output of the last command.

## Operations

Operations combine/change previous values within an expression.

Operation | Symbol(s) | Operands | Result
--- | --- | --- | ---
Addition | + | 2 | The sum of the two operands.
Subtraction | - | 2 | The first operand minus the second.
Multiplication | * or x | 2 | The product of the two operands.
Division | / | 2 | The first operand divided by the second.
Exponentiation | ^(n) | 1 | The operand raised to the power of n.
