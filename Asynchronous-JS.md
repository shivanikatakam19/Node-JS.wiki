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
* Rejected: The promise has failed. There may be a problem, like the server not responding.   

* The promise constructor takes only one argument which is a callback function
* The callback function takes two arguments, resolve and reject
     * Perform operations inside the callback function and call resolve if everything goes well.
     * If desired operations do not go well then call reject.

![image](https://github.com/user-attachments/assets/b2cd71e0-9adb-4b1c-bae3-5baf77b839c5)

**Handling Multiple Promises:**
1. using promise.all()   
![image](https://github.com/user-attachments/assets/e78d1e66-d196-4b9e-8f28-412413939650)   

2. using promise.isSettled()   
![image](https://github.com/user-attachments/assets/d2c6372e-ddbd-4b0b-baa7-c35bdb796b56)

3. using promise.race()   
![image](https://github.com/user-attachments/assets/53d47d70-ea2c-4eae-a2b8-eb1e205464d4)

4. using promise.any() and finally()   
![image](https://github.com/user-attachments/assets/33e58215-c98a-489d-887a-c5864089e4d8)

**Chaining Promises:**   
![image](https://github.com/user-attachments/assets/2a6e6258-69bd-4ae7-ad64-62df1a0ba3ff)

### Async and await

* The async function allows us to write promise-based code as if it were synchronous. This ensures that the execution thread is not blocked.
* The await keyword is used to wait for a promise to resolve. It can only be used within an async block.   
![image](https://github.com/user-attachments/assets/eb339db3-2f61-4f92-9b21-7930f314abb5)






