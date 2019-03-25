# Research for project

##  **How I researched this project**
I took about 2 weeks researching this project as I wanted an in depth understanding of the problem at hand.  I began researching watching the lecture videos and with wikipedia.  I looked into Thompson's construction through wikipedia and found nearly everything I needed to know there.  I also checked out a few links from Thompson's construction's wiki page and found a lot of information relevant to the project.  I also learned a lot from Introduction to Graph Theory by Richard Trudeau which explained and consolidated the concepts of Graph Theory for me.  I also found the lecture material incredibly helpful as well as the videos.

## How a regex engine works and history
A regular expression engine is designed for string pattern matching and has a wide range of applications such as detecting strings in a text or substrings.  Regex engines first originated in 1968 and were improved upon by many programmers, in the programming language Perl more complicated forms of the regex engine arose.  Regex engines are ubiquitous today and are found in all good text editors, IDE's and browsers.  Regular expressions can be broken down into Boolean or, quantifiers and wildcards I will give examples of these below:

* **Boolean or** eg: (A|B) will detect either an 'A' or a 'B' but not both
* **Quantifiers** these include commands used to quantify so operations such as:
  *  '?' operator which means one or zero occurrence eg: 1? will accept a blank or '1' but will not accept strings such as 11 or 1111
  * &ast; operator indicates zero or more occurrences of the character and is similar to the command above but will accept strings such as 1111 eg: 1&ast; accepts blank or any number of 1s
  * '+' operator indicates one or more of the preceding element and is very similar to &ast; eg: ab+c accepts abc, abbbc but does not accept ac and that is the crucial difference between '+' and &ast;

## Explanation of theory behind the project
The majority of theory takes place in the operators class.  Each NFA I've created can be thought of as a graph and I will include diagrams of the operations I've included in this project below:

![concatenation operator](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/concat.png)
![ends with operator](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/ends.png)
![Kleene star](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/kleenestar.png)
![Or Operator](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/or.png)
![Plus operator](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/plus.png)
![Question operator](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/question.png)
![Starts with operator](https://github.com/Ultan-Kearns/GraphTheoryProject/blob/master/Images/starts.png)

## Resources and why I chose them
https://en.wikipedia.org/wiki/Regular_expression - This resource gave me insights into how to use and perform regular expressions, it explained the background and history of regular expressions as well as their purpose.  It also told me about the POSIX standard for regex engines and offered a helpful diagram on the Kleene star.

* https://www.regular-expressions.info/engine.html - This site gave me a lot of information on regex engines and how they are supposed to perform. It also gave me some examples of what to implement in the regular expression engine.

* https://www.princeton.edu/~mlovett/reference/Regular-Expressions.pdf - This is a long resource and is about 196 pages I used this resource for reference as it offered more insights into how to apply the ideas discussed in lectures.  This resource is from Princeton University located in New Jersey.

* https://medium.com/@DmitrySoshnikov/building-a-regexp-machine-part-1-regular-grammars-d4986b585d7e - This resource goes over regular grammars and talks about building a regex engine.  It provided helpful diagrams and explanations which I tried to implement into the final build of the project.
    * https://medium.com/@DmitrySoshnikov/building-a-regexp-machine-part-2-finite-automata-nfa-fragments-5a7c5c005ef0 - This is essentially part two of above resource and discusses nfa fragments.
    
* https://www.goodreads.com/book/show/388049.Introduction_to_Graph_Theory - This resource goes over the theory behind Graph theory which I thought would be useful for this module(Highly recommended book).  I found the ideas in this book were particularly useful and it really helped me understand what graph theory is and it's applications.  The book is more theory based and provided a lot of useful information which I applied to this project.
   
* https://en.wikipedia.org/wiki/Thompson's_construction - This resource defines the implementation of thompsons construction and describes the theory behind it.  This resource was indispensable and really brought the whole project into focus for me.  It goes over everything that is necessary to know about the project in order to complete it.  It's also an interesting concept and shows how graph theory is applied in computer science.

* https://en.wikipedia.org/wiki/Infix_notation - Explains what infix notation is and also how it differs from postfix which really gave me a lot to think about in trying to apply the shunting yard algorithm.

* Course Materials - The course materials provided much needed information which really helped in developing this project.  I probably wouldn't have been able to break the problem down if not for the video lectures as they helped clarify in my mind what I was misunderstanding about the project.  The slides were also helpful and I thought I'd supplement the course with the book I mentioned above, together they really provided a great introduction into the field of graph theory. 

## Things I learned
As I researched more and more about the project I found that the problem could be broken down into a series of smaller problems.  As I see it the project can be broken down into two sections, the shunting yard algorithm implementation and the series of NFA's to perform the regular expression on a query string.  Once I started drawing diagrams for the NFA's I found that the pieces of the project were easy to understand and that I couldn't see the forest from the trees.  I began trying to implement the full Posix set late into the project as I couldn't completely understand how to implement the concepts in code.  When I went through the code in the video lectures I found that when I broke each issue I was having down that I could easily solve the smaller problems and I could build up the solution for the bigger and more complex problem.