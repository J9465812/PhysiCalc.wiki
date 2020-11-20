We have already discussed several different aspects of forming numbers in PhysiCalc. Now we need to put them all together to create a full measurement.

In PhysiCalc, numbers can be formatted in many different ways, but the all have several things in common:
* A value: This is a number that, as the name suggests, represents the actual quantity being expressed. This number can be written in scientific notation.
* An uncertainty: This represents how certain you are that your number is accurate. A smaller number indicates a more accurate measurement. This component is optional and defaults to 0. If you want to include uncertainty in your input, put "+-" after the value and follow it with the uncertainty. Like the value, this number can also be written in scientific notation.
* Units: These are the units for the measurement. They are always placed at the end of a number. If you don't put any units, the measurement will be assumed to be dimensionless.

It is also important that you don't put any spaces between any of the components of your numbers. If you do, they won't parse properly.

The simplest measurements that parse properly are just numbers like **1** or **4520**, using scientific notation, these can be written as **1E1** and **4.52x10^3**. We can also add uncertainty: **1E1+-4E-4** and **4.52x10^3+-5**. Finally, adding units gives us: **1E1+-4E-4m/s^2** and **4.52x10^3+-5K**.