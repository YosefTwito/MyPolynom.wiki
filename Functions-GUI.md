 * This class represents a collection of mathematical functions which can be presented on a GUI window and can be saved (and load) to file. 
 * @author: YosefTwito
***
> Where ever you see "function" might refers to one of those (Monom, Polynom, ComplexFunction).
## _The Functions_GUI:_ 

### Functions_GUI parameters:
1. Functions_GUI is an ArrayList contains functions (Monoms, Polynoms, ComplexFunctions).

### The functions of the Functions_GUI are:

Constructors:
1. Functions_GUI (): Declaration of a new ArrayList.

Functions:
* Functions_GUI is implemented as an ArrayList, hence, it overrides ArrayList functions.
* Also has:
1. initFromFile(String file): Builds a new Functions_GUI with the functions presented as Strings in the file.
2. saveToFile(String file): Writes the functions of Functions_GUI as Strings in the given file.
3. public void drawFunctions(int width, int height, Range rx, Range ry, int resolution): Creates a new window which display a Graph with the given parameters and draw the Functions_GUI functions in it.
4. drawFunctions(String json_file): same as the one above (3), but initialize the parameters out of the json_file.
