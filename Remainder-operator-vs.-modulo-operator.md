The _diff_ function makes extensive use of the modulo operator. Unfortunately, the »%« in JavaScript is not a true modulo operator, but simply returns the remainder of a division.

* JavaScript‘s % operator is a **remainder** operator.
* Python’s % operator is a **modulo** operator.

The difference is especially noticeable with negative values for the divisor:

<table>
<tr><th></th><th>mod -3</th><th>rem -3</th></tr>
<tr><td align="right">-3</td><td align="right">0</td><td align="right">0</td></tr>
<tr><td align="right">-2</td><td align="right">-2</td><td align="right">-2</td></tr>
<tr><td align="right">-1</td><td align="right">-1</td><td align="right">-1</td></tr>
<tr><td align="right">0</td><td align="right">0</td><td align="right">0</td></tr>
<tr><td align="right">1</td><td align="right">-2</td><td align="right">1</td></tr>
<tr><td align="right">2</td><td align="right">-1</td><td align="right">2</td></tr>
<tr><td align="right">3</td><td align="right">0</td><td align="right">0</td></tr>
</table>

For this reason, a separate function for the modulo operator was implemented in Undoh:

`static #modulo(n: number, d: number): number { return ((n % d) + d) % d; }`

More detailed information on the topic can be found here:

[Wikipedia Modulo Operation](https://en.wikipedia.org/wiki/Modulo_operation)