I'm trying to develop an analogy to illustrate why people should write simpler code. I'm basing it off of transportation and based on me trying to get around NYC.

If you drop new code in front of someone, how quickly can they get to ![](http://s2.quickmeme.com/img/e1/e1cd867bc826d2e0cb3d654c7f92b3a561ded6676bf7637df357c4cb96c8d9d3.jpg)?

The less someone has to spend to understand your code, the faster they can start contributing.

How hard is it to get around your city? How far can you get knowing:

1. We drive on the right hand side
2. Red means stop, green means go
3. ST run east/west, AVE run north/south
4. The C train alternate schedule for the construction on March 25th

How about your code? How far can you get knowing:

1. A basic level of coding
2. An advanced familiarity with the language
3. Knowledge of the patterns and tools used within the organization
4. Knowledge of the patterns and tools used within the team
4. You just made something only you understand

Do you even know what other people in your organization would find familiar?

## How to make code easier to navigate

* Use standard build systems: npm scripts, Makefiles, etc.
* Low complexity
* Standard interfaces
* Code review
* Code review with outsiders
* **Code like you have short-term memory loss**
![](https://img.memesuper.com/68ebf95889a8efc554eebe7a5fb3fc5b_memento3-memento-dont-believe-his-lies_1050-591.jpeg)

## Signs your code is hard to navigate

* You have to learn something new to understand the code
* You have to touch many things to do one change
* You have to have multiple windows open to trace logic
* It's impossible to create a concise snippet
* Code analysis tools won't process your code (dynamic imports, anything that breaks jump to definition)
* Code no one knows what it does
* "Here be dragons" code

https://css-tricks.com/write-better-code-3-levels-code-consistency/ calls this "consistency"

## The "Hello World" test

Does your code look like it was copy pasted from an example? If so, good. Example code typically:

* doesn't do a lot
* is readable
* well documented/self-documenting
* uses the simplest syntax possible

Would you be proud to put the code you wrote in the README for the project?