# Operators class

## What it does
The operators class is where the regex detection takes place.  It is in this class where the regular expression detection is done.  The class is made up of 4 functions and 2 classes.  The classes state and NFA are used to build a graph which can be used to detect regular expressions.

## How it works
The operators class contains a function called match which takes two strings, this is called when you are performing a test or entering in user data.  The match function then calls pofixNfa function which takes in the postfix expression which creates the NFAs for performing the regex operations.  The NFA created is then navigated in two for loops contained in the function, if the for loop does not find that the current state is in the end state by the time the loops finish the operation returns false.