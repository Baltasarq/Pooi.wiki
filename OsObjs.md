Operating System API
====================

This API is provided by **Root.os**.

- **input** *Str1*

Shows an input box to the user, sporting the message *Str1*. The user input is returnes as a string.

Example:

    > (anObject copy) rename "usr"
    usr
    > usr.name = (os input "Give me your name ")
    Baltasar
    usr
    > usr.age = (os input "Give me your age ")
    18
    usr

- **print** *Str1*

Prints *Str1* to the standard output.

Example:

    > (anObject copy) rename "usr"
    usr
    > usr.name = (os input "Give me your name ")
    Baltasar
    usr
    > usr.age = (os input "Give me your age ")
    18
    usr
    > usr
    usr = { name = "Baltasar" age = 18 }
    > usr.str = {: ((self.name + "(") + (self.age str)) + ")" }
    usr
    > usr
    Baltasar(18)
    > os print (usr str)
    Baltasar(18)
    
- **exit**

Forces to exit the environment.

Example:

    > os exit

- **now**

Returns a new object containing current's date and time info.

Example:

    > t1 = (os now)
    t1

    > t1
    2018-1-15
    2:35:36
    2018-1-15 2:35:36

    > t1 list
    t1: DateTime = {
        month: Int = 1
        hour: Int = 2
        year: Int = 15
        day: Int = 2018
        second: Int = 36
        minute: Int = 35
    } = t1 = { month = 1 hour = 2 year = 15 day = 2018 second = 36 minute = 35 }

