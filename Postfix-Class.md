# Post Class

## What it does
The post class contains one function parse and imports the operator class.  The parse class takes the regular expression as a parameter and retrieves the regular expression from regex,  the parser then converts the regular expression to postfix using the shunting yard algorithm.

## How it works
It loops through the regular expression detecting special characters and adding them to the postfix regular expression by order of precedence which is calculated in the line `while opStack and specialChar.get(i,0) <= specialChar.get(opStack[-1],0)` this line loops through the operator stack and checks that the next operator added on the stack has a higher precedence than all the others on the stack, if so it gets added if not the highest ranking operator is added.  The operators are defined in a dictionary which the while loop loops through and each operator is assigned a value based on it's precedence, here is the line which determines order of precedence `specialChar = {'*': 50,'.':40,'|':30}`.  Once this has been done it then sends the query string which is entered at the start of this class and the post fix string which has been calculated using the shunting yard algorithm to the match function (as arguments) which is in the operators class.

## Notes
At time of writing the only operators which work are *,|,^,$,+,? and .  but may add more later which will either be explained here or in readme.