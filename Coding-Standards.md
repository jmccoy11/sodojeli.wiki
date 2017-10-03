go back to the <a href="https://github.com/jmccoy11/sodojeli/wiki#contents"><strong>Table of Contents</strong></a><br />
go back to <a href="https://github.com/jmccoy11/sodojeli/wiki/Team-Dynamics">Team Dynamics</a><br />

#** **Coding Standards** **

##**Summary**
  This page serves as a place for the team to collaborate on the standards we would like each team member to implement in the creation of CSS, HTML, Java, Javascript, and PHP code.

##**<span id="links">Links</span>**
- <a href="#css">CSS</a>
- <a href="#html">HTML</a>
- <a href="#java">Java</a>
- <a href="#javascript">Javascript</a>
- <a href="#php">PHP</a>

##** **<span id="css">CSS</span>** **
go back to <a href="#links">Links</a>
<br />

_content here..._

<br />

##** **<span id="html">HTML</span>** **
go back to <a href="#links">Links</a>
<br />

_content here..._

<br />

##** **<span id="java">Java</span>** **
go back to <a href="#links">Links</a>
<br />

_Classes_

- Classes need to have a curly brace on the next line
  
  Example:
  `public NewClass`
  `{`
   &emsp;`...class lines of code...`
  `}`
<br />

_Methods_

- Methods need to have a curly brace on the next line (subject to change if the team wants the change)
  
  Example:
  `public static void main(String[] args)`
  `{`
  &emsp; `...method lines of code...`
  `}`
<br />

_Variables_
- Constants are in all caps
- If a constant needs spaces, use underscores to represent the spaces
<br />


_Naming Conventions_
- Be descriptive of what the method or variable is for (ie. int playerPostionX; , private int getPlayerPositionY( ))
- Boolean values or methods that return a boolean value should be predicated by is/can/has/etc.
<br />

_Comments_
- JavaDoc/CodeBlock the purpose for the method in the first section and a second section should cover what/why the parameter variables and return values are and what they are used for.
  
  Example:
  `/*`
  &emsp;` * Entry point for the program.`
  &emsp;` * `
  &emsp;` * @param args - String array of command line arguments.`
  &emsp;` */`
  `public static void main(String[] args)`
  `{`
  &emsp; `...method lines of code...`
  `}`
  <br />
- Inline comments should provide direction as to what the line of code is intended to accomplish if it is not apparently clear
  
  Example:
  `int a = 1;`
  `int b = 2;`
  `String trueFalseStatment  = (a < b) ? "The statement is TRUE." : "The statement is FALSE."; //This statement checks if a is less than b and sets trueFalseStatment to say if the statement is true or false`
  <br />

##** **<span id="javascript">Javascript</span>** **
go back to <a href="#links">Links</a>
<br />

_content here..._

<br />

##** **<span id="php">PHP</span>** **
go back to <a href="#links">Links</a>
<br />

_Models/Classes_

<br />

_Controllers_

<br />

_Views_

<br/>

_Variables_
- private variables need to be predicated by an underscore ( _ )

<br />

_Conditional Statements_
- The curly brace should go on the same line as the if, else-if, else, for, while, etc line.

  Example:
  `if(a > b) {`
  &emsp; `...conditional code here...`
  `}`

<br />

<br />