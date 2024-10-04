* JavaScript(JS) is a high-level, interpreted programming language primarily used to make web pages interactive.
* Used for both frontend (client-side) and backend (server-side) development, among other areas.
* All major browsers support it.

### Variables in JavaScript:

* Variables are containers for storing data and they can declared in 4 ways:
   
   1. Automatically
   1. using "let"
   1. using "var"
   1. using "const"

Declaring variables automatically:

![image](https://github.com/user-attachments/assets/ddb24164-01dc-4956-91cb-9b8adba62b60)

using "let":

![image](https://github.com/user-attachments/assets/d20b6efb-b752-40a1-9208-80dc35e16944)

using "var":

* The "var" keyword is used in JS code from 1995 to 2015. 
* It should only be used in code written for older browsers.

![image](https://github.com/user-attachments/assets/99a184dc-e2c7-4df0-8e9c-37208d9d00ea)

using "const":

* These are constant values and cannot be changed.

![image](https://github.com/user-attachments/assets/799cb7f2-40a3-48dc-8d93-6d244a04a846)    
![image](https://github.com/user-attachments/assets/0cd59b37-4ae0-4d0f-a933-b41947301ba0)

### JavaScript Identifiers:

* All JavaScript variables must be identified with unique names.
* These unique names are called identifiers.
* Identifiers can be short names (like x and y) or more descriptive names (age, sum, totalVolume).
* The general rules for constructing names for variables (unique identifiers) are:
    1. Names can contain letters, digits, underscores, and dollar signs.
    1. Names must begin with a letter.
    1. Names can also begin with $ and _ .
    1. Names are case sensitive (y and Y are different variables).
    1. Reserved words (like JavaScript keywords) cannot be used as names.

* We can declare many variables in one statement:

   **let person = "John Doe", carName = "Volvo", price = 200;**

### JavaScript Datatypes

1. String
1. Number
1. Bigint
1. Boolean
1. Undefined
1. Null
1. Symbol
1. Object

**The Object Datatype:**
* The object data type can contain both built-in objects, and user-defined objects:
* Built-in object types can be objects, arrays, dates, maps, sets, intarrays, floatarrays, promises, and more.

* A JS variable can hold any type of data.
* To operate on variables, it is important to know something about the type.
* Without data types, a computer cannot safely solve this:
  > let x = 16 + "Volvo";

  Note: When adding a number and a string, JavaScript will treat the number as a string.

* JavaScript evaluates expressions from left to right. Different sequences can produce different results:
  > let x = 16 + 4 + "Volvo";   
  > 20Volvo // the output of the above statement

* JavaScript types are dynamic
  > let x;          // Now x is undefined   
  > x = 5;          // Now x is a Number   
  > x = "John";     // Now x is a String

**Strings:**   
![image](https://github.com/user-attachments/assets/c7c9a304-c79d-4d19-bb3b-4dd3f2e5b489)

**Numbers:**   
![image](https://github.com/user-attachments/assets/2995e963-7df1-4217-84a5-0a47e6ec3d18)

**Bigint:**    
![image](https://github.com/user-attachments/assets/f3001ed4-ea9d-4a62-932f-472d30d924fb)

**Boolean:**   
![image](https://github.com/user-attachments/assets/eaa04244-1624-4254-ab0a-f68690f0f8f6)   
![image](https://github.com/user-attachments/assets/ffaeb02f-75b5-4c82-a821-a6f85a8d9abb)

**Undefined:**   
![image](https://github.com/user-attachments/assets/2c913dab-d497-483b-9830-263d69ae2ad1)

**Null:**   
![image](https://github.com/user-attachments/assets/9a19c13f-87d8-4fe0-b6e7-8554b25a4f1a)

**Object:**   
![image](https://github.com/user-attachments/assets/852a19a8-4542-4206-9ad8-bbc698cac257)

### Operators in JavaScript:

1. Arithmetic Operators
1. Comparison (Relational) Operators
1. Bitwise Operators
1. Logical Operators
1. Assignment Operators
1. Special Operators

**Arithmetic Operators:**
* Arithmetic operators are used to perform arithmetic operations on the operands. The following operators are known as JavaScript arithmetic operators.
![image](https://github.com/user-attachments/assets/8bcea36f-37a2-4390-bb79-e9a132402519)

**Comparison (Relational) Operators:**   
![image](https://github.com/user-attachments/assets/2e422833-a0a5-4dea-8ed6-3ade23300169)   

**Bitwise Operators:**   
![image](https://github.com/user-attachments/assets/b4cc526c-8068-4670-8484-66f05fdbe631)

**Logical Operators:**   
![image](https://github.com/user-attachments/assets/a8b199f6-0456-4cc4-8c1e-bafa9e2a6ca8)   

**Assignment Operators:**   
![image](https://github.com/user-attachments/assets/5619c02c-679d-4686-9923-758d9a42f453)   
![image](https://github.com/user-attachments/assets/4c041dcf-0b77-4693-bd72-7270a9132381)   

**Special Operators:**   
![image](https://github.com/user-attachments/assets/922de55a-099a-4d8a-9aed-7a08efb5bd77)

* Terenary Operator   
![image](https://github.com/user-attachments/assets/436ec554-eb7d-44d9-b2a8-23420f2abe66)   

![image](https://github.com/user-attachments/assets/0c2e4137-3b98-403e-bdb0-13fb7d6a9126)   

* typeof Operator   
The JavaScript typeof operator returns the data type of a variable or expression.   

![image](https://github.com/user-attachments/assets/fd531662-fba1-45d6-b69b-f06da51b2b7c)   

### Control Flow (if statements, loops)

**Statements**

* if-else
* switch
* break
* continue
* return

**if-else:**
![image](https://github.com/user-attachments/assets/d51db6a0-dff3-43e8-85c0-27ad8c45958a)    
![image](https://github.com/user-attachments/assets/ff0c3e00-254a-4fb1-b13e-d254fcebd721) 

**switch without break:**  
![image](https://github.com/user-attachments/assets/f33ab9c8-578b-44b6-a47e-c2f89a933bda)   

**switch  with break:**   
![image](https://github.com/user-attachments/assets/30c7c0df-b60b-4f45-88f9-a5f27fa2053d)

**Loops**

**for:**   
![image](https://github.com/user-attachments/assets/23fc356f-db5a-4f2b-9e98-cd46f8a93962)

**while, do-while:**   
![image](https://github.com/user-attachments/assets/af3c8f06-9cdc-4ab6-954f-2f284a719bba)   

**Control flow modifiers:**   
![image](https://github.com/user-attachments/assets/defeb02e-49a4-4ec9-815e-28f3473f68ef)   


### Functions and Scope:

JavaScript functions are defined with the function keyword.  

1. Function Declaration   
* A function declaration is the most common way to define a function in JavaScript. It starts with the function keyword, followed by the function name, parentheses () that can hold parameters, and curly braces {} that contain the code to be executed.   
![image](https://github.com/user-attachments/assets/55fb3d54-0968-48a9-ada0-cd2fd8aabb57)   

2. Function Expression   
* A function expression defines a function as part of an expression. The function can be anonymous (no name) or named.   
![image](https://github.com/user-attachments/assets/64566a03-8e2c-4e67-85fc-d8d2bd627266)

3. Anonymous Function   
* An anonymous function is a function without a name. It’s typically used as a callback or inside function expressions.   
![image](https://github.com/user-attachments/assets/28fb9caa-215b-4709-8f54-ced2c75060fa)   

4. Arrow Function(ES6)   
* An arrow function provides a shorter syntax for writing functions, introduced in ES6. It uses the => syntax and is often used for callbacks and functional programming.   
![image](https://github.com/user-attachments/assets/291eb594-2cfb-4283-9a5d-630466a96bc1)   
* Arrow functions implicitly return the result when written on one line without curly braces {}

5. Parameters and Arguments
* Parameters are the variables listed in the function declaration, used to receive values.
* Arguments are the actual values passed to the function when invoking it.   
![image](https://github.com/user-attachments/assets/d483f9f9-db2f-4afe-82b8-6c7a0852f101)   

6. Return Value
* Functions can return values using the return keyword. When return is used, the function stops executing and the value is returned to the caller.   
![image](https://github.com/user-attachments/assets/f30dcf56-e0bf-4718-bacc-fc69d82e684d)

7. Default Parameters (ES6)
* Default parameters allow you to initialize function parameters with default values if no arguments are passed or if undefined is passed.   
![image](https://github.com/user-attachments/assets/3e2b0fee-1a0e-4f5c-bf3b-da1ffadbf018)

8. Immediately Invoked Function Expression (IIFE)
* An IIFE is a function that runs immediately after it’s defined. This is often used to avoid polluting the global namespace or to create isolated scopes.   
![image](https://github.com/user-attachments/assets/ca235347-f875-4d7e-a90d-f5142d10c1d2)   

**Scope:**   
* Scope refers to the accessibility of variables and functions in different parts of the program.
* It determines where variables, functions, and objects can be referenced or accessed.   
   
**1. Global Scope**
* Variables declared outside of any function or block are considered to have global scope. 
* These variables can be accessed and modified from anywhere in the code.   
![image](https://github.com/user-attachments/assets/d57b94f9-14f1-4534-b4c2-56707e4c118e)

**2. Local/Function Scope**
* Variables declared inside a function are limited to the local scope of that function, meaning they cannot be accessed from outside the function.   
![image](https://github.com/user-attachments/assets/991d09c7-9f31-43ef-b8c5-0448a8236fb3)   

**3. Block Scope (introduced in ES6) ** 
* variables declared using let and const inside blocks (such as loops, conditionals, etc.) are scoped to that specific block.   
![image](https://github.com/user-attachments/assets/8f0503ef-a0eb-4687-83d9-70be2912d60f)   
 
**4. Lexical Scope**   
![image](https://github.com/user-attachments/assets/bc06eddf-6908-4ec4-83fd-d09272dd4ad1)


### Arrays
* An array is an ordered collection of items (called elements) stored at indexed positions. 
* Arrays in JavaScript can store different types of data (numbers, strings, objects, etc.), and their length is dynamic, meaning they can grow or shrink as needed. 

**Creating and Accessing Elements in Arrays:**   
![image](https://github.com/user-attachments/assets/708e3a2c-e372-4484-b3eb-a3b41f48a781)   

**Modifying Array Elements:**    
![image](https://github.com/user-attachments/assets/88f9c37d-8aa7-476a-b5a5-8b75431e1082)

**Common Array Methods:**   
![image](https://github.com/user-attachments/assets/b3612f0d-953a-4bf7-a04b-2f5567dc7d2e)    
![image](https://github.com/user-attachments/assets/375b891a-a35a-4d41-ba5e-642afd452b78)

**Looping through Arrays:**   
![image](https://github.com/user-attachments/assets/a2a984f1-42e2-4892-851a-270960e2b99a)


### Objects
* An object is an unordered collection of key-value pairs (also known as properties).
* Objects are commonly used to represent more complex data structures.

**Creating and Accessing Elements in Objects:**   
![image](https://github.com/user-attachments/assets/921899b2-838c-4d53-abf0-14360e7bd751)   

**Modifying Object Properties:**   
![image](https://github.com/user-attachments/assets/1a48a4c8-1ca1-426b-97e1-8b25811fd87d) 

**Methods in Objects:**   
![image](https://github.com/user-attachments/assets/207159de-5a71-427a-a7b5-e84ee1829daf)  

**Common Object Methods:**   
![image](https://github.com/user-attachments/assets/cec73feb-8451-403c-8187-4c3ae1ab6652)   
![image](https://github.com/user-attachments/assets/f37c40b1-ac74-485b-8839-1fd4cad4219c)

**Looping through Objects:**   
![image](https://github.com/user-attachments/assets/7106033a-d6d1-4f23-aa5d-5fb3080b9e07)




















 


















   



