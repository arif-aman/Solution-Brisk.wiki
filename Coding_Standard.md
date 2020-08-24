Solution Brisk. Coding Standard.
Every person follows different coding standard based on their best practices. Coding standard is required because there may be many developers working on different modules so if they will start inventing their own standards then source will become very un-manageable and it will become difficult to maintain that source code in future. So, a coding standard acts as the blueprint for all the term to decipher the code. There are few guidelines which can be followed while coding in PHP. 
1. Indenting and line Length: Use the indent of 3 spaces and don’t use any tab. It is recommended to keep lines at approximately 75-80 characters long. 
2. Control Structures: These include if, for, while, switch, etc. control statements should have one space between the control keyword and opening parenthesis, to distinguish them from function calls. After finishing conditional statement only use one space between round bracket and curly bracket. 
Example: 
switch (condition) { 
case 1: action1;
 break; 
case 2: action 2; 
 break; 
 default: defaultaction; 
 break;
 } 

3. Function Calls: Functions should be called with no spaces between the function name, the opening parenthesis, and the first parameter; space between commas and each parameter, and the semicolon. Example: 
$var = first($name, $id, &address); 
4. Function Definitions: Function declarations follow the Allman style. 
Example: 
Function firstFunction ($avg1, $avg2) { 
If (condition) { 
Statement; 
} 
return $var; 
} 

5. Comments: C style comments (/* *\) and c++ comments(//) are both use.
6. PHP code tags: Always use <?php?> to delimit PHP code, not the <? ?> shorthand. 
This is required for PHP compliance and is also the most portable way to include PHP code on different operating systems and setup. 
7. Variable Name: 
•	We follow camel case for variable declaration, first word starts with small latter and after all the words start with capital latter for separator, no space between words. 
Example: $myClass; $schoolLibrary. 
•	Global constants should be all caps with ‘_’ separators. 
•	Example: define('MIN_VALUE', '0.0'); define('MAX_VALUE', '1.0'); 
8. Make Functions Reentrant: Function should not keep static variables that prevent a function from being reentrant. 
9. Alignment of Declaration Block: Block of declaration should be aligned. 
10. One Statement per line: There should be only one statement per line unless the statements are very closely related. 
11. Short Methods or Functions: Methods should limit themselves to a single page of code. 
12. Use and and or Instead of && and ||: FuelPHP recommends you to use and and or instead of && and || in terms of code legibility. Example: // not this... if ($var == false && $other_var!= 'some_value') // but this if ($var == false and $other_var != 'some_value') 
13. Use Yoda Notations for Comparisons: Using Yoda notations is recommended when using comparisons with ==, ===,!=, !==, etc... This is the complete opposite from CakePHP. Example: // recommended if (null === $value) { // ... } // not recommended if ($value === null) { // ... }
