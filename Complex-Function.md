* This class represents a complex function of type g(f1(x),f2(x)), where both f1, f2 are functions (or complex functions), x is a real number and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))). 
* @author: _YosefTwito_
***

## _The ComplexFunction:_ 
> Where ever you see "function" might refers to one of those (Monom, Polynom, ComplexFunction).
### ComplexFunction parameters:
1. l - the left side function (f1(x)).
1. r - the right side function (f2(x)).
3. OP - the Operation (g).

### The functions of the ComplexFunction are:

Getters :
1. to use in some other functions (etc. copy..).

Constructors:
1. ComplexFunction (function l): Set a new ComplexFunction with this.l=l and OP=None.
2. ComplexFunction (String o, function l , function r): Set a new ComplexFunction with this.l=l, this.r=r and this.OP=o.
3. ComplexFunction (): empty ComplexFunction.

Functions:
1. f(double x): to compute the value of the ComplexFunction at point x.
2. toString(): prints the ComplexFunction in the ComplexFunction form.
3. function initFromString(String s): initialize a new function from a String (s).
4. equals (Object ot): check and return if ot function equals to ours.
5. copy(): return a deep copy of this ComplexFunction.
6. plus(function fR): set this.l=this, this.r=fR and this.OP=Plus.
7. mul(function fR): set this.l=this, this.r=fR and this.OP=Times.
8. div(function fR): set this.l=this, this.r=fR and this.OP=Divid.
9. max(function fR): set this.l=this, this.r=fR and this.OP=Max.
10. min(function fR): set this.l=this, this.r=fR and this.OP=Min.
11. comp(function fR): set this.l=this, this.r=fR and this.OP=Comp.