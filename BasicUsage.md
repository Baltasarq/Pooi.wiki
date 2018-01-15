Basic Usage
===========
**Pooi** is an interpreter, thus responding to the behaviour of a REPL (<a target="_blank" href="https://en.wikipedia.org/wiki/Read–eval–print_loop">Read-Eval-Print loop</a>).

**Pooi** does only understand messages to objects, employing its own syntax, as shown below.

[In the following examples, the user input is prefixed by '>', and the Pooi's answer follows in the next line. Also, remember that all of this is greatly simplified by means of the GUI's tools.]


    <obj> <msg> [<param1>] [[<param2>]...]]

So, for example, in order to calculate the addition of 4 and 2:

    > 4 + 2
    6

That is the only syntax available. In order to create complex messages, you need to divide the whole message in smaller messages, enclosing them in pairs of parenthesis. For example:

    > (4 + 2) + 6
    12

Object creation is achieved by copying. A new instance is created by copying the *anObject* prototype.

    > (anObject copy) rename "Point"
    Point

Once an object has been created, new attributes can be added simply by assigning them to values. **Pooi** will create new attributes, or modify existing ones, as needed.

    > Point.x = 0
    Point
    > Point.y = 0
    Point

You can also create new messages. Messages are enclosed in curly brackets, and the code is separated by the params by a colon (':'). Multiple instructions are separated by semicolons (';'). For instance, a message *set* would need two parameters: the new *x* and *y* coordinates.

    > Point.str = {: ((self.x str) + ", ") + (self.y str) }
    Point
    > Point.moveTo = { a b: self.x = a; self.y = b }
    Point

The *str* message converts the info present in the object to a single string. The way to show its data can be changed by writing a new method in the object.

    > Point list
    Point: Object = {
        str  = {: ( ( ( self.x str ) + ", " ) + ( self.y str ) ); }
        moveTo a b = {a b : ( self set "x" a ); ( self set "y" b ); }
        x: Int = 0
        y: Int = 0
    }

    > Point
    0, 0

So, a new prototype has been created. **Point** will be used for two-dimensional point new instances. In the code below, the *p1* **Point** is created.

    > (Point copy) rename "p1"
    p1
    > p1 moveTo 100 100
    p1
    > p1
    100, 100







