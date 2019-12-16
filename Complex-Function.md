Complex function built from an arithmetic operator (Plus, Times, Divid, Max, Min, Comp , None, Error) and two functions where each function can be a polynom or monom or a Complex function.

## There are 5 constructors, one of them is for the programmers only:

1. Default constructor: **For programmers only** Initializes ComplexFunction with the None operator and left function at null 
and right function at null although it is forbidden to initialize the right-hand side at null when the operator is None, so the use of this constructor is for programmers only.

2. A constructor that accepts parameters: The constructor receives for the string operator and two functions one to the right and one to the left, each function can be a monom or polynomial or a complex function itself.    
The constructor works as follows:
 Identifies the desired operator and initializes all the respective parameters.
Note that if the user gives the function the Operators: None or Error, the constructor prints an exception.

3. A constructor that accepts parameters: The constructor gets an operator and two functions one to the right and one to the left, the constructor will convert the operator to a string and send the values to constructor number 2.

4. Constructor that accepts one function: the constructor puts it as the left function, the operator will be None and the right function will be null.

5. Copy Constructor of complex function: Shallow copy constructor.

## The main functions of the complex function department:

