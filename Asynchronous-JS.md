### High Order Functions and Callbacks

* A function that takes a function as an argument is called High Order function.  
* A callback is a function passed as an argument to another function in JavaScript.   
 
![image](https://github.com/user-attachments/assets/eb11e96c-600d-40b2-8d5b-31b3960ca15e)   

**Callback Hell:**   
* Callback hell refers to the situation in JavaScript where multiple nested callbacks create complex, deeply indented code, often called the “pyramid of doom.”   
![image](https://github.com/user-attachments/assets/212d9090-7285-4f8e-8e05-12bd3b681e76)

Difference between callback and callback hell:    
![image](https://github.com/user-attachments/assets/af598b09-496a-43c1-8f9a-c4609cf69c74)

* To solve these callback hell promises are introduced in JS.

### Promises

* A promise in JavaScript is like a container for a future value.
* A promise lets you keep working with your code while waiting for something else to finish, like loading data from a server. When the data is ready, the promise will deliver it.

A promise can be in one of three states:
* Pending: The promise is waiting for something to finish. For example, waiting for data to load from a website.
* Fulfilled: The promise has been completed successfully. The data you were waiting for is now available.
* Rejected: The promise has failed. Maybe there was a problem, like the server not responding.   

