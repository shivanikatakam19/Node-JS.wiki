* NPM (Node Package Manager) is the default package manager for Node.js, and it helps developers install, manage, and share reusable code (packages or modules).
* NPM makes it easy to manage dependencies for your project and install useful libraries.

**1. Setting Up NPM in a Project**
* When you start a new Node.js project, the first step is to create a package.json file. 
* To create a new package.json file in your project, navigate to the project folder in your terminal and run:
`npm init`

**2. Installing Packages**
* NPM allows you to install packages from its registry, and these packages can be used in your project.   
To install the package locally: `npm install <package-name>`   
To install the package globally: `npm install -g <package-name>`   
Installing a specific version: `npm install <package-name>@<version>`   

**3. Managing Dependencies**
There are two main types of dependencies:

* Dependencies (dependencies): Required for your application to run. Installed when running npm install without any arguments.
* Dev Dependencies (devDependencies): Used during development (e.g., testing frameworks, linters) but not required in production. These can be installed with the --save-dev flag.
`npm install <package-name> --save-dev`   

Remove a package: `npm uninstall <package-name>`

**4. Installing All Dependencies**
* When you clone a project that already has a package.json file, you can install all the project dependencies by running: `npm install`

**5. NPM Commands**
* To see if any installed packages have updates available: `npm outdated`
* To update a specific package to the latest version: `npm update <package-name>`
* To update all project dependencies to their latest versions: `npm update`
* If the node_modules directory is deleted or corrupted, you can reinstall all dependencies by running: `npm install`
* To install packages based on package-lock.json: `npm ci`

**6. Semantic Versioning (SemVer)**
NPM uses Semantic Versioning (SemVer) for package versioning. Versions are typically represented in a format like 1.2.3, where:

* 1 is the major version,
* 2 is the minor version, and
* 3 is the patch version.   

The symbols used for versioning in package.json:

* ^1.2.3: Allows updates to minor or patch versions (e.g., 1.3.0, 1.2.4).
* ~1.2.3: Allows updates to patch versions only (e.g., 1.2.4, but not 1.3.0).

**7. Global vs. Local Packages**   
Local Packages
* Installed within your project directory (in node_modules).
* Accessible only in the context of that project.   

Global Packages
* Installed globally and accessible from anywhere on your system.
* Typically used for command-line tools and utilities.

**8. Using npx to Run Packages**
* In modern versions of NPM (v5.2.0+), npx is included to run local or global NPM packages without needing to install them globally.   
`npx create-react-app my-app`

**9. Managing Scripts with NPM**   
![image](https://github.com/user-attachments/assets/c60a46c9-db37-45fb-8b87-b836bc449501)

**10. NPM Configuration**
* NPM can be configured using the npm config command. For example, you can set a custom registry or proxy:   
`npm config set registry https://registry.npmjs.org/`   
`npm config set proxy http://proxy.example.com:8080`   

To view the current configuration: `npm config list`
