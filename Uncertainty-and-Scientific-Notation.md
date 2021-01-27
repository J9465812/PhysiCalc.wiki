Uncertainty and scientific notation are tools used by physicists to express their measurements more concisely and accurately. This page will teach you what they are as well as how to use them in PhysiCalc.

### Uncertainty

Uncertainty is a measure of how accurate you believe your measurement is. It is usually expressed as a range above and below a center value. For example, **5.5±0.5** means that you are certain that the value lies between 5 and 6. In PhysiCalc, numbers are written in the same way except the **±** character can be replaced with **+-** since it is not on most keyboards.

Uncertainty is propagated during calculations, so any values calculated from other uncertain values will have an uncertainty that represents the uncertainty in your initial values.

For those of you interested in the math, the uncertainties of sums and differences are simply the sums of the uncertainties of the operands. For multiplication and division, the uncertainties are converted into percentages and then added and converted back for the final uncertainties. The uncertainty of the result of an exponentiation is the percent uncertainty of the operand multiplied by the exponent.

### Scientific Notation

Scientific notation is a technique for representing very large and very small numbers in a compact and efficient way. In scientific notation, a number is represented as a coefficient multiplied by a power of ten: **2.5*10^2**, for example, is 250. Notice that the exponent can be very large and positive to represent large numbers, such as the mass of the sun, which is **1988470000000000000000000000000** (or **1.98847x10^30**) kilograms, as well as very large and negative to represent very small numbers, such as the planck length, which is **0.00000000000000000000000000000000001616255** (**1.616255*10−35**) m.

In PhysiCalc, scientific notation can be written in three ways: **x10^**, **\*10^**, and **E**. **x10^** and **\*10^** are exactly the same except for the symbol used for multiplication: 1.23x10^4 or 1.23*10^4. The third is often called "big E notation". It is common in many simpler calculators, just insert a capital **E** between the coefficient and the exponent: **1.23E4**.

All three of these notations are equally good, so it is up to you to chose which one you use. PhysiCalc always prints out its output using big E notation.