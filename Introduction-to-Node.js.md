* Node.js is a runtime environment allowing developers to execute JavaScript code on the server side, outside the web browser.
* Traditionally, JavaScript was mainly used for client-side web development, but with Node.js, it can also be used for server-side development, enabling full-stack JavaScript applications.

**Key Concepts of Node.js:**

1. JavaScript Runtime Environment: 
* Node.js allows you to run JavaScript on the server, rather than just in the browser. 
* It provides various modules and tools for server-side programming, file system manipulation, database communication, networking, and more.

2. Non-blocking, Event-driven Architecture: 
* Node.js is designed to handle asynchronous operations efficiently. It uses an event-driven, non-blocking I/O model. 
* This means that instead of waiting for one task to complete before moving on to the next, Node.js handles tasks in parallel, making it highly efficient for I/O-heavy operations like reading files or interacting with databases.   
![image](https://github.com/user-attachments/assets/f2692a13-dd2e-41bc-8d31-81fa0500477d)

3. Single-threaded with Event Loop:
* Node.js operates in a single-threaded environment but uses an event loop to manage multiple tasks concurrently. 
* This event loop allows it to manage thousands of connections concurrently without the need to create a new thread for each request.

4. NPM (Node Package Manager): 
* Node.js comes with NPM, the largest ecosystem of open-source libraries and packages. Developers can easily download and integrate various third-party libraries or modules into their Node.js applications.
* NPM enables rapid development with reusable components.

Installing Node.js and NPM:
[click here to download node. js](https://nodejs.org/en/download/package-manager)

### Event Driven Programming model

Event-driven programming means the flow of the program is determined by events such as user actions (clicks, input), messages from other programs, or I/O operations. In JavaScript, especially in the context of Node.js, the program architecture revolves around events.

* **Events** are signals that something has happened in the system. For instance, data being received from a server, a file being read from disk, or a user interacting with a web page.
* **Event listeners** (or handlers) are functions that are called when a specific event occurs. They wait for these events to happen and respond when the event is emitted.

`const EventEmitter = require('events');`   
`const emitter = new EventEmitter();`   
`// Define an event listener`   
`emitter.on('greet', () => {`   
`console.log('Hello, an event has occurred!');`   
`});`   
`// Emit the event`   
`emitter.emit('greet');`   
`// Output: Hello, an event has occurred!`

### Non-Blocking I/O Model

