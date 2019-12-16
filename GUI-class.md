With the GUI class you can represent a collection of functions graphically as well as do things like save a collection of function to a file and import a collection function from a file.
In order to represent the functions graphically, we used the StdDraw department of Princeton universities.

## There are 3 constructors:
1. Constructor that accepts parameters: Constructor gets the width and length of the window, the resolution and the range of numbers on the axes, the function displays a collection of functions graphically on a window.

2. Default constructor: Displays the collection of functions graphically on a window with deflective parameters

3. Constructor that accepts JSON file: Displays the function collection graphically on a window with parameters taken from the JSON file, if one of the parameters is not well-read or the path to the file is incorrectly thrown exception but in any case will display the functions graphically with the window's default values.

## The main functions of the GUI function department:

1.saveToFile: A function that saves ComplexFunction functions to a file from a list.note throws IOException.

2.initFromFile: A function that puts ComplexFunction functions from a file into a list.note throws IOException.




