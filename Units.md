Units are the means of denoting what a value represents. There are many different units. However, most of them fall into a few distinct categories:

* Metric Units - The metric system is the standard for all scientific study. Its most common basic units are the meter (m), the kilogram (kg), and the second (s). PhysiCalc always expresses it's results in metric units unless specifically told otherwise.
* Imperial Units - The Imperial System is a very old system of units that is falling out of favor due to the rising popularity of metric units. However, they are still quite common in some places, so they are useful to know. Some common imperial units are the foot (ft), the pound (lbs), and the second (which is also a metric unit).
* "Natural" Units - These units are based on the properties of objects around us. Common ones are years (yr), Solar Masses (solarMass), and astronomical units (AU). They are often considered quite imprecise because of their nature, so they aren't often used for very precise measurements. They are normally used to put very large or small measurements in context by comparing them to more familiar quantities. (Jupiter is about 5.2 AU from the sun, meaning it is 5.2 times farther than the Earth. This is much more understandable that saying it is 778000000 km from the sun.)

Each unit has an abbreviation. This is a way of representing the unit without having to type out its full name. The abbreviation for meters is "m", seconds is "s", etc. PhysiCalc only accepts the abbreviations for units, so it is a good idea to familiarize yourselves with them.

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

When combining units, be careful to avoid placing them in an order that has multiple meanings. For example, ms could be meter-seconds, or milliseconds. PhysiCalc will always use the interpretation with the fewest distinct units, so in our previous example, ms would be interpreted as milliseconds. To avoid this, simple change the order the units are written in.

Some derived units are so common that they are given their own name and abbreviation. One example of such a unit is a Newton (N), which is equivalent to kgm/s^2. If the result of a calculation can be expressed using such a unit, it will be done so automatically.

If you need a measurement in specific units. You can use the "in" keyword: **1m/s in mi/hr** will convert 1 meter per second into miles per hour. You can only convert to a unit that denotes the same type of quantity. Trying to do otherwise results in the calculator giving an error message.

Note: For a complete list of all the base units PhysiCalc accepts, enter the "list units" command.