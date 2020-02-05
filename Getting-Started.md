# Getting Started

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

That's it for this quick guide, if you want to know more, there are several other pages with information on other, more specific topics.