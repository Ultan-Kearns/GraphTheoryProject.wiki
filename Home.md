# **Graph Theory Project Year 3 - Ultan Kearns G00343745**
## How to use
**To run project type python regex.py in terminal** then select option 1 to perform on custom input or 2 to test predetermined input.
## About this project
**Basic info section: This project is coded in python and uses 3  classes to perform  a regular expression on a string and evaluates to true or false depending on if the regular expression is detected in the query string. 
Version: Python 3.6.7**
### Operators used
This project is designed to perform regular expressions so far I have implemented concatenate '.', Kleene star '*' and the or '|' operations in this regular expression engine.  Added new operators recently these include '+','?','^' and '$'
This project was coded using **python version 3.6.7** which is currently the latest version and the project is composed of three classes.
### Classes and Architecture  
The three classes are as follows: 
1. **Regex.py - which asks user to enter in the expression they wish to perform, this then calls the second class postfix.py which parses the regular expression from infix to postfix, regex.py**
2. **The second class postfix takes in the query string and converts the regular expression to postfix, then it sends the postfix string and query string to the operators class.** 
3. **The operators class is composed up of NFAs to calculate if the regular expression evaluates to true or false based on the input of querystring and the expression itself.**