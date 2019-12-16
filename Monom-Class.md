The Monom class is a mathematical class that produces ax^b objects where a is the coefficient b is the power and x is the variable and for every monom mathematical operations can be done.

## There are 3 constructors:

1. A constructor that accepts two parameters a represents the coefficient and b represents the non-negative power returns a new monom.

2. A copy constructor that receives a monom and returns a new monom which is a copy of the original.

3. A constructor that gets a string and returns a new monom.

####    Examples of bad monoms are the following: 


    7tl , 4^2 , (4+8) , 8*4 , 3/5 , 4..4 , (6-7) , (2+2)x^4 , x^2*3 , 3t,3t^7 , x^2*3 , x*x , 
     (space)ax^b(space) , ax(space)^b , ax^(space)b , ax^-b.

####    Examples of good monoms are the following: 

    a , -a , ax , -ax , x , -x , ax^b , -ax^b , x^b , -x^b , a(space)x^b

**note**: If the string is good the function creates a monom, otherwise the function throws an exception.

## The main functions of the monom department:

* Add: Connects one monom to another monom. 
The function checks whether the powers are different if it then throws an error. Otherwise, the function adds coefficients to each other.

* Multiply: Multiples one monom by one monom.
The function checks whether one of the coefficients of the monomers is 0 if it sets the zero monom. Otherwise, multiply the coefficients and add the powers

* Equals: The function checks whether the monom is equal to a monom in deflection of Epsilon, if the object we receive is polynom or complex function the comparison is done by their comparative function.

* Derivative: The function derivative the monom it receives, By multiplying the coefficient by the power and subtracting 1 by the power.

* F: Calculates the Y value at point X in the monom.

* Is Zero: Checks whether the monom is the zero monom.

* InitFromString: Action done on a monom, but note that the monum will not change at any point but only a new object type function will be created from the string the function receives.

* Copy: Copies a monom to a type object function.
