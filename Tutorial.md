This page containts a comprehensive guide to using PhysiCalc, starting from the very basics and moving up to the most advanced parts of the program.

This guide is also available inside the program itself.

## The Basics

Simple topics needed for even basic operation of PhysiCalc.

### Getting Started

For those of you who are new, here is a quick guide:

Let's start with the basics: simple mathematical calculations. In PhysiCalc, mathematical operations are performed by structures called "expressions". The simplest expressions are just single numbers.

**Example:** Type **1** (whenever I tell you to type something in, always ignore the quotes) and press enter. PhysiCalc will just echo the same number back to you: **1.0±0.0**. Notice the **±0.0**, this will be covered later, for now you can just ignore it. Whenever you finish typing something in, you must hit enter to tell PhysiCalc to start processing your request.

Okay, that's fine, but we want to actually do math. Operations in PhysiCalc are written in what is called "Reverse Polish Notation" or RPN. Operations in RPN are placed after their operands.

**Example:** Type **1 1 +**. This will add 1 + 1 and will output 2.

There are five operations in PhysiCalc: addition (+), subtraction (-), multiplication (* or x), division (/), and exponentiation (^). All of these operations are in RPN, except for exponentiation, which behaves a little differently.

I said you can perform multiple operations at once and I wasn't lying. While typing an expression, the output of one operation can be the operand of another operation.

**Example**: Type **1 1 + 5 \***. This expression reads the **1 1 +** and calculates 2. This then becomes the first operand of the multiplication, which outputs 10.

As mentioned previously, exponentiation is treated differently than other operations. This is because they are treated as unary operators, which only take one operand. To exponentiate in PhysiCalc, you just type the operand followed by the carrot symbol **IMMEDIATELY** (no space) followed by the exponent. Only integer exponents are supported.

Ex: Type **5 ^2**. This will square 5 and output 25. Now type **0.5 ^3**. This will cube 0.25, giving 0.125.

### Uncertainty

Uncertainty is a measure of how accurate you believe your measurement is. It is usually expressed as a range above and below a center value. For example, **5.5±0.5** means that you are certain that the value lies between 5 and 6. In PhysiCalc, numbers are written in the same way except the **±** character can be replaced with **+-** since it is not on most keyboards.

Uncertainty is propagated during calculations, so any values calculated from uncertain will have an uncertainty that represents the uncertainty in your initial values.

For those of you interested in the math, the uncertainties of sums and differences are simply the sums of the uncertainties of the operands. For multiplication and division, the uncertainties are converted into percentages and then added and converted back for the final uncertainties. The uncertainty of the result of an exponentiation is the percent uncertainty of the operand multiplied by the exponent.

### Scientific Notation

Scientific notation is a technique for representing very large and very small numbers in a compact and efficient way. In scientific notation, a number is represented as a coefficient multiplied by a power of ten: **2.5*10^2**, for example, is 250. Notice that the exponent can be very large and positive to represent large numbers, such as the mass of the sun, which is **1988470000000000000000000000000** (or **1.98847x10^30**) kilograms, as well as very large and negative to represent very small numbers, such as the planck length, which is **0.00000000000000000000000000000000001616255** (**1.616255*10−35**) m.

In PhysiCalc, scientific notation can be written in three ways: **x10^**, **\*10^**, and **E**. **x10^** and **\*10^** are exactly the same except for the symbol used for multiplication: 1.23x10^4 or 1.23*10^4. The third is often called "big E notation". It is common in many simpler calculators, just insert a capital **E** between the coefficient and the exponent: **1.23E4**.

All three of these notations are equally good, so it is up to you to chose which one you use. PhysiCalc always prints out its output using big E notation.

### Units

Units are the means of denoting what a value represents. There are literally dozens of different units. However, most of them fall into a few different categories:

* Metric Units - The metric system is the standard for all scientific study. Its most common basic units are the meter (m), the kilogram (km), and the second (s).
* Imperial Units - The Imperial System is a very old system of units that is falling out of favor due to the rising popularity of metric units. However, they are still quite common in some places, so they are useful to know. Some common imperial units are the foot (ft), the pound (lbs), and the second (which is also a metric unit).
* "Natural" Units - These units are based on the properties of objects around us. Common ones are years (yr), Solar Masses (solarMass), and astronomical units (AU). They are often considered quite imprecise because of their nature, so they aren't often used for very precise measurements. They are normally used to put very large or small measurements in context by comparing them to more familiar quantities. (Jupiter is about 5.2 AU from the sun, meaning it is 5.2 times farther than the Earth. This is much more understandable that saying it is 778000000 km from the sun.)

 You may have noticed the parenthesis following each unit. These parenthesis contain what is called the abbreviation for the unit. This is a way of representing the unit without having to type out its full name. The abbreviation for meters is "m", seconds is "s", etc. PhysiCalc only accepts the abbreviations for units, so it is a good idea to familiarize yourselves with them.

Some units, especially metric units, can be modified with a prefix. This changes the size of the unit to a larger or smaller value. For example, 1m (one meter) is a pretty small unit, but with the prefix "k", it becomes 1km, or one kilometer, which is equivalent to 1000m. PhysiCalc accepts these prefixes: 
* **p** (pico-, trillion times smaller)
* **n** (nano-, billion times smaller)
* **μ** (micro-, million times smaller)
* **m** (milli-, thousand times smaller)
* **c** (centi-, hundred times smaller, normally only used in cm, or centimeters)
* **k** (kilo-, thousand times larger)
* **M** (mega-, million times larger)
* **G** (giga-, billion times larger)
* **T** (tera-, trillion times larger)

With these prefixes, a single unit such as a meter can easily show the size of an atom (50 picometers), and the distance between the Sun and Saturn (1.4 Tm).

Units can be multiplied and divided with each other to create new units. For example, meters can be divided by seconds to create m/s, a unit of velocity. These units are called "derived units". In PhysiCalc, multiplying units is done by placing them right next to each other as in sm (second-meters), any units in the denominator are placed after a slash (/), like so: m/s. Units can also be raised to a power using the carrot symbol (^): m^3.

Some derived units are so common that they are given their own name and abbreviation. One example of such a unit is a Newton (N), which is equivalent to kgm/s^2. If the result of a calculation can be expressed using such a unit, it will be done so automatically.

If you need a measurement in specific units. You can use the "in" keyword: **1m/s in mi/hr** will convert 1 meter per second into miles per hour. You can only convert to a unit that denotes the same type of quantity. Trying to do otherwise results in the calculator giving an error message.

### Number formatting

We have already discussed several different aspects of forming numbers in PhysiCalc. Now we need to put them all together to create a full value.

In PhysiCalc, numbers can be formatted in many different ways, but the all have several things in common:
* A value: This is a number that, as the name suggests, represents the actual quantity being expressed. This number can be written in scientific notation.
* An uncertainty: This represents how certain you are that your number is accurate. A smaller number indicates a more accurate measurement. This component is optional and defaults to 0. If you want to include uncertainty in your input, put "+-" after the value and follow it with the uncertainty. Like the value, this number can also be written in scientific notation.
* Units: These are the units for the measurement. They are always placed at the end of a number. If you don't put any units, the measurement will be assumed to be dimensionless.

It is also important that you don't put any spaces between any of the components of your numbers. If you do, they won't parse properly.

The simplest measurements that parse properly are just numbers like **1** or **4520**, using scientific notation, these can be written as **1E1** and **4.52x10^3**. We can also add uncertainty: **1E1+-4E-4** ans **4.52x10^3+-5** . Finally, adding units gives us: **1E1+-4E-4m/s^2** and **4.52x10^3+-5K**.

### Expression Formatting
### The ans Keyword
### The List Command
## Advanced
### Labels
### The bind Command