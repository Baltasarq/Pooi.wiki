General purpose API
===================
The general purpose API consists of the objects: **Int**, **Real**, **Str**, **Bool** and **DateTime**. The **Lib** object also contains the **Math** object.

- **Int**: Provides support for integer numbers.

Operators are just methods names like: +, -, *, /. The always return a result in the same set of the object receiving the message, so *5 / 2* returns 2, while *5.0 / 2* returns 2.5.

* *real*

Returns the value as a **Real**.

Example:

    > 42 real
    42.0

* *str*

Returns the value as a string.

Example:

    > ("The meaning of life: " + (42 str))
    The meaning of life: 42

* *abs*

Returns the absolute value.

Example:

    > x = 100
    Root

    > x -= 142
    -42

    > x abs
    42

* **neg?**

Returns true or false depending on the value being negative or not.

Example:

    > 42 neg?
    false

- **Real**: Provides support for real numbers.

Operators are just methods names like: +, -, *, /.

* *int*

Returns the value as an **Int**, truncating it.

Example:

    > 42.8 int
    42

* *round*

Returns the value as an **Int**, rounding it.

Example:

    > 41.8 int
    42

* *str*

Returns the value as a string.

Example:

    > ("The meaning of life: " + (42.0 str))
    The meaning of life: 42

* *abs*

Returns the absolute value.

Example:

    > (0 - 42) abs
    42

* **neg?**

Returns true or false depending on the value being negative or not.

Example:

    > 42.0 neg?
    false

- **Bool**: Provides support for boolean values.

* **not**

Negates the boolean value.

Example:

    > true not
    false
    > false not
    true

* **true?**

Returns true or false depending on itself.

    > true true?
    true

    > false true?
    false

- **Str**: Provides support for strings of characters.

* **num?**

Determines whether a string holds a number.

Example:

    > "42" num?
    true

* **int**

Converts a string to an integer number.

Example:

    > "42" int
    42

* **real**

Converts a string to a real number.

Example:

    > "42" real
    42.0

* **at** *Int1*

Gets the character at position *Int1*, as a String.

Example:

    > "42" at 0
    4
    > ("42" at 0) is? Str
    true

* **empty?**

Determines whether the string is empty or not.

Example:

    > "42" empty?
    false

* **upper**

Converts a string to upper case.

Example:

    > "a" upper
    A

* **lower**

Converts a string to lower case.

Example:

    > "A" lower
    a

* **trim**

Converts a string to a new string without leading or trailing spaces.

Example:

    > ("  42   " trim) len
    2

* **sub** *Int1* *Int2*

Extracts a new string from positions *Int1* to *Int2*.

Example:

    > "hello, world" sub 0 5
    hello

