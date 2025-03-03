## Error Handling Techniques:

### 1. Synchronous Code: Try/Catch   
* Use try/catch blocks to handle errors in synchronous code. For example:    
`try {`   
`// Code that may throw an error`   
  `const result = someSynchronousFunction();`   
  `console.log(result);`   
`} catch (error) {`   
`console.error('Synchronous error:', error);`   
`}`

### 2. Asynchronous Code: Callbacks, Promises, and Async/Await:
* Error-First Callbacks:   
  -> Follow the Node.js convention where the first argument is an error:   
`someAsyncFunction((err, result) => {`   
`  if (err) {`   
`    console.error('Async error:', err);`   
`    return;`   
`  }`   
`  console.log(result);`   
`});`

* Promises and .catch():   
`somePromiseFunction()`   
`  .then(result => console.log(result))`   
`  .catch(error => console.error('Promise error:', error));`

* Async/Await with Try/Catch:   
`async function runAsyncTask() {`   
`   try {`   
`     const result = await someAsyncOperation();`   
`      console.log(result);`   
`   } catch (error) {`   
`   console.error('Async/Await error:', error);`   
`   }`   
`}`   
`runAsyncTask();`

### 3. Express Error Handling Middleware:
* In Express applications, centralize error handling with middleware:   
`// Error handling middleware`   
`app.use((err, req, res, next) => {`   
`   console.error('Express error:', err);`   
`   res.status(500).json({ message: 'An error occurred', error: err.message });`   
`});`

### 4. Global Error Handlers:
* For unhandled errors and promise rejections, use:   
`process.on('uncaughtException', (error) => {`   
`   console.error('Uncaught Exception:', error);`   
`   // Consider shutting down the process gracefully`   
`});`   
`process.on('unhandledRejection', (reason, promise) => {`   
`console.error('Unhandled Rejection at:', promise, 'reason:', reason);`   
`});`

## Debugging Techniques:

### 1. Logging
**Console Logging:** Use console.log, console.error, etc., for quick debugging.   
**Logging Libraries:** Use tools like [Winston](https://www.npmjs.com/package/winston) or [Bunyan](https://www.npmjs.com/package/bunyan) for structured logging and log level management.

### 2. Debuggers and Tools
* **Node.js Built-In Debugger:** Start your app with `node inspect app.js` and set breakpoints.
* **Visual Studio Code Debugger:** VS Code has excellent built-in debugging support; simply set breakpoints and run your app in debug mode.
* **Chrome DevTools:** You can attach Chrome DevTools to Node.js using the `--inspect` flag:   
![image](https://github.com/user-attachments/assets/f6839f87-5f28-4c77-883e-7142a17e7782)

### 3. Development Utilities
* **Nodemon:** Automatically restart your Node.js app when files change:   
![image](https://github.com/user-attachments/assets/eed2df23-a93b-4e1f-9519-585a1a7f89f6)
* **ESLint:** Use linters to catch syntax and potential runtime errors before they occur.

### 4. Testing and Monitoring
* **Unit Testing:** Use frameworks like Mocha, Jest, or Jasmine to write tests that catch errors early.
* **Monitoring in Production:** Tools like PM2, New Relic, or Sentry can help you monitor and capture errors in production.
