A polynomial is a collection of monoms that are joined by 2 artemic operations + or - .

Below is a link to Wikipedia: [wikipedia - Polynomial](https://en.wikipedia.org/wiki/Polynomial).

In our project, we chose to implement the mathematical polynomial structure by the data structure linked-list.

## The constructor:
The constructor gets a string that it becomes a polynomial by creating all the monoms from the polynomial and adding to a linked list that will form the polynomial.
If and when one of the monomers fails to create successfully because it is not in the proper monom format as we defined the software will throw an exception.
We also note that this constructor take down normal spaces before the whole process, and during the process arranges that the monoms will be arranged in the polynom from the high to the low power, and if during the process one of the monoms is reset as a result of a strong consolidation, we will remove this monom which is basically 0.

Examples of bad polynoms are the following:
(3x^2+1),(3x^2+1)*(9x+11),-(7x+7x^5)...

Examples of good polynoms are the following:
x, 3+1.4x^3-34x, 2+2x^2+4x^5,a(space)x^b+cx^d

## The main functions of the monom department:

