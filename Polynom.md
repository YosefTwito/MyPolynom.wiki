* This class represents a Polynom with add, multiply functionality, it also should support the following:
* Riemann's Integral: [wikipedia page.](https://en.wikipedia.org/wiki/Riemann_integral)
* Finding a numerical value between two values (currently support root only f(x)=0).
* Derivative
* @author YosefTwito
***
## _The Polynom:_ 
### Polynom's parameters:
1. Polynom implemented as a collection of Monoms, in the shape of an ArrayList<Monom>.
  
### The functions of the Polynom are:

Constructors:
1. Polynom(): Set place in the memory for new empty Polynom.
2. Polynom(String s): Set a new Polynom with values converted out of s.

Functions:
1. f(double x): return the value of the Polynom at point x.
2. add(Polynom_able p1): get a Polynom and add him to our Polynom.
3. add (Monom m1): get a Monom and add it to the our Polynom.
4. substract(Polynom_able p1): get a Polynom and subtract it from the our Polynom.
5. subtract(Monom m1): get a Monom and subtract it from our polynom.
6. multiply(Polynom_able p1): get a Polynom and Multiply it with our Polynom.
7. equals(Polynom_able p1): get a Polynom and return true if the Polynoms are equal.
8. isZero(): return true if the Polynom is equal to 0.
9. root(double x0, double x1, double eps): get x0 and x1 and return the intercept with
the x axle by a offset of eps.
10. copy(): return a deep copy of our Polynom.
11. derivative(): return a new Polynom which is a derivative of our Polynom.
12. area(double x0, double x1, double eps): get x1 and x0 and return the area between
them, computed in Riemann sum.
13. toString(): create a String which is equal to the Polynom.
14. Iterator<Monom> iterator(): pointer to our Polynom parts.
15. Multiply(Monom m1): multiply our Polynom by m1.
16. sortP(): this function sort our Polynom so larger power Monoms will appear first.