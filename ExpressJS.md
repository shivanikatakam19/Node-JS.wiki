* Express.js is a fast, minimalist web framework for Node.js.
* It simplifies building web applications and APIs by providing robust features to handle routing, middleware, templates, and HTTP requests and responses.

**Key Features of Express.js:**  
1. **Routing:** Express provides a powerful routing mechanism to define different HTTP methods (GET, POST, PUT, DELETE, etc.) and associate them with specific paths.
1. **Middleware:** It supports middleware functions that can be used for request preprocessing, logging, authentication, error handling, etc.
1. **Templating Engines:** Express supports various templating engines (like EJS, Pug, and Handlebars) for rendering dynamic HTML pages.  
1. **Error Handling:** You can easily manage errors with custom error-handling middleware.
1. **Static Files:** Serve static files (images, CSS, JavaScript) from a specified directory.
1. **Flexible:** Express is minimalistic, but it’s highly extensible, allowing you to add other packages and features as required.

**Installing Express:**   
`npm init -y    (Initialize a Node.js project - if not already initialized)`   
`npm install express     (Install Express.js in the project)`

**Basic Structure of an Express Application:**   
`// Import the express module`   
`const express = require('express');`   
`const app = express();  // Create an express application`   

`// Define a basic route`   
`app.get('/', (req, res) => {`   
`   res.send('Hello, World!');`   
`});`

`// Set the app to listen on a port`   
`const PORT = process.env.PORT || 3000;`   
`app.listen(PORT, () => {`    
`   console.log("Server running on port" + ${PORT});`   
`});`

**Routing:**    
`// Handle GET requests`   
`app.get('/home', (req, res) => {`   
`   res.send('Welcome to the Home page');`   
`});`
   
`// Handle POST requests`    
`app.post('/submit', (req, res) => {`   
`   res.send('Form Submitted');`   
`});`

`// Handle DELETE requests`   
`app.delete('/delete/:id', (req, res) => {`   
`   const { id } = req.params;`   
`   res.send("Item with id" + ${id} + "deleted");`   
`});`

**Middleware:**
* Middleware functions are functions that have access to the request, response, and the next function in the application’s request-response cycle. They can modify the request or the response, or terminate the request-response cycle.   

`app.use((req, res, next) => {`   
`   console.log('Request made:', req.method, req.url);`   
`   next(); // Pass control to the next middleware or route handler`   
`});`

**Serving Static Files:**
* Express allows you to serve static files (like images, CSS, JavaScript files) using express.static.

`app.use(express.static('public'));  // Serve files from the 'public' folder`

**Template Engines:**   
* Express supports template engines like EJS, Pug, and Handlebars to render dynamic HTML. For example, using EJS:   

![image](https://github.com/user-attachments/assets/da53d8c2-0cb0-4369-aee8-24a76109f5f8)

**Error Handling:** 
* You can define custom error-handling middleware to catch errors and handle them in a unified way.

`// Catch-all error handler (404)`    
`app.use((req, res, next) => {`   
`   res.status(404).send('Page not found');`   
`});`

`// Centralized error handler (500)`   
`app.use((err, req, res, next) => {`   
`   console.error(err.stack);`   
`   res.status(500).send('Something went wrong!');`   
`});`


