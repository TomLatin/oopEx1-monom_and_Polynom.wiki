A polynomial is a collection of monoms that are joined by 2 artemic operations + or - .

For more info: [wikipedia - Polynomial](https://en.wikipedia.org/wiki/Polynomial).

In our project, we chose to implement the mathematical polynomial structure by the data structure linked-list.

## The constructor:
The constructor gets a string that it becomes a polynomial by creating all the monoms from the polynomial and adding to a linked list that will form the polynomial.
If and when one of the monomers fails to create successfully because it is not in the proper monom format as we defined the software will throw an exception.
We also note that this constructor take down normal spaces before the whole process, and during the process arranges that the monoms will be arranged in the polynom from the high to the low power, and if during the process one of the monoms is reset as a result of a strong consolidation, we will remove this monom which is basically 0.

Examples of bad polynoms are the following:
(3x^2+1),(3x^2+1)*(9x+11),-(7x+7x^5)...

Examples of good polynoms are the following:
x, 3+1.4x^3-34x, 2+2x^2+4x^5,a(space)x^b+cx^d

## The main functions of the polynom department:
* Add monom: Adds a monom to the polynom. First, the function checks whether a monom exists in a polynom that has the same power as the given monom, if so they are connected.
If the function does not find an equally power, then add the monom to the polynom using a linked list function
and then the linked list is sent to check if we destroyed the polynomial sort in the process ie whether the polynomial is not sorted from high to low power, if the polynomial is not sorted it will be corrected
We note that the polynom list necessarily will always be arranged from large to small and there will also be
no repetition of the same power.

* Add polynom: Adds a polynom to the polynom. as follows:  Go over the polynom you want to connect and add a monom monom to the desirable polynom. This is done thanks to the function that adds monom with polynom.

* Copy: Copies the polynom and returns an function type Polynom.(Deep copy)

* F: Calculates the Y value at point X in the polynomial

* Multiply monom: Multiples one polynomial by another monom.as follows: pass the polynom in the form of a monom-monom and multiply every monom that belongs to the polynom in the giveing monom

* Multiply polynom: Multiples one polynomial by another polynomial.as follows: pass the giving polynom named p1 in the form of a monom-monom and  multiply every monom that belongs to the polynom p1 in the giveing polynom.
Connecting the multiplication of monom in polynomial will be the desired result.

* Subtract: Subtract one polynomial from another polynomial. as follows: Multiplies the giving polynom named P1 by -1 and then add P1 to the polynom that needs to be subtracted from P1.

* Equals: Checks whether one polynom is equal to the object P1.as follows:
if p1 is polynom: Compare a monom in the first polynom to a monom in the second polynom if they are not equal then return false.
This is how all monomes are checked, if all are equal return true.
if p1 is monom or complex function the comparison is done by their comparative function

* is Zero: Checks whether the polynomial is the zero polynom.as follows: We will go over the polynom in a monom-monom if every monom is the zero monom then the polynom is the zero polynom, because our linked list is always without repetition of power.

* Root: The function accepts both X0 and X1 and needs to find the intersection of the function with the X axis between the two points.
Compute a value x' (x0<=x'<=x1) for with |f(x')| < eps. assuming (f(x0)*f(x1)<=0, else should throws runtimeException.

* Area: The function receives both X0 and X1 points and needs to find the area above the x axis of the function between the two points. compute a Riman's integral from x0 to x1 in eps steps.Verify that positive epsilon is considered trapezoidal areas starting from X0 in Epsilon steps until we reach X1 only for positive heights for these X values, the amount of these areas is the area requested.

* Derivative: The function derivative the polynomial it receives. We will go over the polynom in a monom-monom Then every monom is derived. The interconnection of all the derived monomers will form the derived polynomial

* InitFromString: An action done on a Polynom But note that the Polynom will not change at any point but only a new object type function will be created from the string the function receive.


