* Node.js is a runtime environment that allows developers to execute JavaScript code on the server side, outside of the web browser.
* Traditionally, JavaScript was mainly used for client-side web development, but with Node.js, it can also be used for server-side development, enabling full-stack JavaScript applications.

**Key Concepts of Node.js:**

1. JavaScript Runtime Environment: 
* Node.js allows you to run JavaScript on the server, rather than just in the browser. 
* It provides various modules and tools to enable server-side programming, file system manipulation, database communication, networking, and more.

2. Non-blocking, Event-driven Architecture: 
* Node.js is designed for handling asynchronous operations efficiently. It uses an event-driven, non-blocking I/O model. 
* This means that instead of waiting for one task to complete before moving on to the next, Node.js handles tasks in parallel, making it highly efficient for I/O-heavy operations like reading files or interacting with databases.   
![image](https://github.com/user-attachments/assets/f2692a13-dd2e-41bc-8d31-81fa0500477d)

3. Single-threaded with Event Loop:
* Node.js operates in a single-threaded environment but uses an event loop to manage multiple tasks concurrently. 
* This event loop allows it to manage thousands of connections concurrently without the need to create a new thread for each request.

4. NPM (Node Package Manager): 
* Node.js comes with NPM, the largest ecosystem of open-source libraries and packages. Developers can easily download and integrate various third-party libraries or modules into their Node.js applications.
* NPM enables rapid development with reusable components.

Installing Node.js and NPM:
[click here to download node.js](https://nodejs.org/en/download/package-manager)

NPM(Node Package Manager):
* NPM (Node Package Manager) is the default package manager for Node.js. 
* It is a tool that allows developers to install, manage, and share reusable code modules or libraries in Node.js projects.

**Key Features of NPM:**

1. Package Management:
* NPM allows you to install third-party packages (libraries or modules) into your project, manage their versions, and handle dependencies between packages. 
* These packages are usually hosted on the NPM registry (https://www.npmjs.com/).

2. Version Control:   
* NPM ensures that packages can be installed with specific versions, which helps in maintaining compatibility with your project. 
* If a package has dependencies, NPM will install those dependencies automatically, ensuring that all the required modules are present.   

3. Script Management:   
* NPM allows you to define custom scripts (like building, testing, or starting your application) in your project’s package.json file, making it easier to automate tasks and run commands.

4. Publishing Packages:   
* NPM enables developers to publish their libraries or tools to the NPM registry so that others can install and use them. 
* This allows for sharing open-source software with the developer community.

Core Concepts of NPM:
1. Package:   
* A package is any directory that contains a package.json file, which describes the project or module. It can be a library, tool, or even an entire application.
* A package typically contains reusable code and metadata about the package, including its name, version, author, dependencies, and scripts.

2. Registry:   
* The NPM registry is an online database that stores publicly available packages. Developers can use the NPM client to download and install these packages. 
* The registry also allows developers to publish their packages for others to use.

3. Dependencies:   
* When you install a package, it might have other packages it depends on. NPM handles this by automatically installing the required dependencies for you.

**Basic NPM Commands:**
1. Initialize a Project: **npm init**
* You can also use npm init -y to automatically generate the package.json file with default settings.
2. Install a Package: **npm install <package_name>**   
* This command installs a package and saves it to your node_modules folder.
* To save a package as a dependency in package.json, use the --save flag (now default behavior)
3. Install a Package Globally: **npm install -g <package_name>**
4. Uninstall a Package: **npm uninstall <package_name>**
5. Update Packages: **npm update**
* This command updates all the installed packages in your project to their latest versions, according to the package.json file.
6. List Installed Packages: **npm list**
7. View Package Information: **npm view <package_name>**
8. Run Scripts: **npm run <script_name>** Example: npm run start

