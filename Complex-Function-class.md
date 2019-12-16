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

* plus: this method will add selected function f to this function. Note that we copy the function accepted by the method and so if the original function changes it will not change in the complex function also if f is null the software throws an exception.

* mul: this method will multiply selected function f with this function. Note that we copy the function accepted by the method and so if the original function changes it will not change in the complex function also if f is null the software throws an exception.

* div: this method will divide selected function f with this function. Note that we copy the function accepted by the method and so if the original function changes it will not change in the complex function also if f is null the software throws an exception.

* max: this method will return to this function the maximum of the selected function f and this function. Note that we copy the function accepted by the method and so if the original function changes it will not change in the complex function also if f is null the software throws an exception.

* min: this method will return to this function the minimum of the selected function f and this function. Note that we copy the function accepted by the method and so if the original function changes it will not change in the complex function also if f is null the software throws an exception.

* comp: This method wrap the function f with this function: this.f(f1(x)) and return to this function. Note that we copy the function accepted by the method and so if the original function changes it will not change in the complex function also if f is null the software throws an exception.

* F: The function calculates the Y value at a point in this Complex Function.

* InitFromString: Action done on a ComplexFunction But note that the ComplexFunction will not change at any point but only a new object type ComplexFunction will be created from the string. The algorithm is recursive 

* Copy: This method return function object that is a copy of The ComplexFunction object that needs to be copied.(deep copy).

* Equals: this method check if given Object c is equals to this ComplexFunction. The test is done by checking whether within a certain number range the two functions return the same Y value when both have the same X value.If one of the values returns the function FALSE then another check is made if 16 digits after the point are equal, then the test continues.
This is all wrapped up in try..catch because if one of the values resets one of the functions and causes a divide by 0 the test will not stop.
We will note that if it is precisely this value that indicates that our functions are not worth our function, you will not be able to recognize them.
