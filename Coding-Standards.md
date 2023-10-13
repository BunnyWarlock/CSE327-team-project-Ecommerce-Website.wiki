# Coding Standards 

Coding standards offer multiple benefits. Coding standards enhance code readability, making it easier to understand and maintain. This consistency also contributes to reduced errors and bugs, resulting in a more reliable codebase. Our goal is to make a dynamic, colorful website. So, we can use JavaScript as a backend programming language. Here are some coding standards of JavaScript we can follow:

 Naming Conventions: Easier to find out, easier to understand the code.  

 Use camelCase, for naming variables & functions.  

 Use PascalCase, for naming classes & constructors.   

 Use UPPERCASE_SNAKE_CASE, for naming constants.  

  

Example: 
const lastName = "Ahmed";
function calculateTotalAmount() {/*code*/}
class UserProfile {/*code*/}
const MAX_VALUE = 100;

Comments and Documentation: Easier to understand any part of code, easier to debug the code and important for future maintenance. 
 Use comments, for complex logic, algorithms or unclear code.
 Use JSDoc style comments, for documenting functions and classes.

Example: 
//calculate the sum using function
function getSum(numbers) {
  /*code*/
}

/*
 * This is user login class
 * @class
 */
class UserLogin {
  /*code*/
}

Variable Declarations: Important for code maintenance, clarity and readability.
Use 'let' for reassigning the variable.
Use 'const' for variables that won't be reassigned.

Example: 
let count = 0;
count = 9;
const PI = 3.1416;

Indentation and Formatting: To get good code, to reduce bugs.
 Use spaces before ‘{‘ and inside the code.
Design good structured formats for good looking code.

Example:
//collected example
function getTotalPrice(allItems) {
    let totalPrice = 0;

    for(let item of allItems) {
        totalPrice += item.price;
    }

    return totalPrice;
}

Error Handling: Easier to handle unexpected situations.
Always handle errors using try-catch blocks or Promise error handlers.

Example:
try {
  fetchData();
} catch (error) {
  console.error("An error occurred:", error);
}
