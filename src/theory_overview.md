# Theory Overview

## Stipulation 1. 
**Pleccative** is a sign, `|`, like `+` and `-`. `|1` would be read as `pleccative one`, `plec one`, or `latus one` for short. A number can only have one sign. A pleccative number is neither positive nor negative, and there is no such thing as a negative pleccative.

`e.g. -|5 is as nonsensical as -+5 or +-5`

---

## Stipulation 2.
The addition of two pleccative numbers adds their absolute magnitudes and preserves the  sign, just as it does when adding two negative numbers or two positive numbers.
$$ (|x) + (|y) = |(x + y) \text{ e.g. } |1 + |2 = |3 $$

---
## Stipulation 3.
$$ \operatorname{mag}(x) = \sqrt[3]{x^3} $$
Adding two numbers with different signs produces a number whose absolute magnitude is the difference of the two numbers magnitudes and whose sign is the sign of the addend with the greater absolute magnitude (or no sign if magnitudes are equal and the sum is:

$$ (|x) + (±y) = |( \operatorname{mag}(x) - \operatorname{mag}(y)| \operatorname{ if }  \operatorname{mag}(x) > |(y)|$$
or



They already do

$$

$$





$$
±(\operatorname{mag}(y) - \operatorname{mag}(x) \text{ if } \text{mag}(x) < \operatorname{mag}(y)\text{ or } 0 \text{ if }  \operatorname{mag}(x) = \operatorname{mag}(y) \\
\text{e.g.} \\
(|5) + (4) = |1 (|5) + (-4) = |1 \\
(|4) + (5) = 1 \\
(|4) + (-5) = -1 (|4) + (4) = 0 \\
(|4) + (-4) = 0 \\
$$

Addition remains commutative with the addition of pleccative numbers, meaning the order does not matter. Formally:

$$ (|x) + (±y) = (±y) + (|x) $$

However, sums involving at least one positive addend, one negative addend, and one pleccative addend are no longer associative, meaning the result will be different depending on the order of operations, just like with ordinary subtraction. For example:

$$
( (|5) + (4) ) + (-4) = (|1) + (-4) = -3 \\
( (4) + (-4) ) + (|5) = (0) + (|5) = |5\\
( (|5) + (-4) + (4) = (|1) + (4) = 3\\
$$

Here we get three different possible results from summing the same three numbers in different orders. This is a consequence of the fact that pleccative numbers effectively behave differently when summing with positive numbers versus negative numbers. We could say that they are ‘contrarian’ in that they always behave as if they took the opposite sign to the non-pleccative addend they are paired with. Therefore, rearranging which number gets paired with the pleccative number will result in the pleccative number behaving differently resulting in a different overall sum.

---
 ## Current Goals / Questions to be Decided

### A) Subtraction
~~Define a constistent extension of subtraction to pleccatives~~
~~- Decide whether |2 - |1 simplifies to |1 or |3 or sommething else.~~
~~- Decide whether |1 - |2 simplifies to -1 or 1 or something else (since ‘-|1’ is~~ ~~nonsensical by Stipulation 1).~~

`Outdated, Will be Updated later.`

> Is 1 or -1 a bad answer? -Lei

> ¯\ _(ツ) _/¯   -Joris


### B) Associativity/Combination
Define an operation ‘combination’ that is associative for the sets of numbers which are no longer associative under addition
(thats not happening)

### C) Multiplication
Decide whether to extend multiplication to the pleccatives (in a way that preserves the results of multiplication of non-negative numbers), or define a new operation that has some of the same properties and allows pleccatives but that does not return the same results as multiplication when given non-pleccative numebrs as addition.
- If the latter, what properties are to be targeted? Associativity? Commutativity? Same absolute magnitude as if multiplying positive numbers with the same absolute magnitudes?
