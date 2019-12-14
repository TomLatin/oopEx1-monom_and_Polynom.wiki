The Monom class is a mathematical class that produces ax^b objects where a is the coefficient b is the holding and x is the variable and for every monom mathematical operations can be done.

## There are 3 builders:

1. A constructor that accepts two parameters a represents the coefficient and b represents the non-negative power returns a new monom.

2. A copy constructor that receives a monom and returns a new monom which is a copy of the original.

3. A constructor that gets a string and returns a new monom.

####    Examples of bad monoms are the following: 


    7tl , 4^2 , (4+8) , 8*4 , 3/5 , 4..4 , (6-7) , (2+2)x^4 , x^2*3 , 3t,3t^7 , x^2*3 , x*x , 
   (space)ax^b(space) , ax(space)^b , ax^(space)b , ax^-b.

####    Examples of good monoms are the following: 

    a , -a , ax , -ax , x , -x , ax^b , -ax^b , x^b , -x^b , a(space)x^b

**note**:If the string is good the function creates a monom, otherwise the function throws an exception.

## The main functions of the monom department:

* Add: Connects one monom to another monom

* Multiply: Multiples one monom by one monom

* Equals: Checks whether one monom is equal to another

* Derivative: The function derivative the monom it receives

* F: Calculates the Y value at point X in the monom

* is Zero: Checks whether the monom is the zero monom

* initFromString

* copy


