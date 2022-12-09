The _diff_ function makes extensive use of the modulo operator. Unfortunately, the »%« in JavaScript is not a true modulo operator, but simply returns the remainder of a division.

* JavaScript‘s % operator is a **remainder** operator.
* Python’s % operator is a **modulo** operator.

For this reason, a separate function for the modulo operator was implemented in Undoh:

`static #modulo(n: number, d: number): number { return ((n % d) + d) % d; }`

