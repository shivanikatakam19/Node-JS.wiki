## MongoDB

To connect Node.js to MongoDB, you can use the official MongoDB Node.js driver or an Object Data Modeling (ODM) library like Mongoose.

### 1. Using the MongoDB Node.js Driver:

Step 1: Install MongoDB Node.js Driver

    npm install mongodb

Step 2: Set up the MongoDB connection

     const { MongoClient } = require('mongodb');

     // MongoDB connection URI
     const uri = "mongodb://localhost:27017"; // Replace with your MongoDB URI

     async function connectToMongo() {
        const client = new MongoClient(uri, { useNewUrlParser: true, useUnifiedTopology: true });
        try {
            // Connect to MongoDB
            await client.connect();
            console.log("Connected to MongoDB");

           // Perform actions like fetching data or inserting data.
           const database = client.db("test"); // Specify the database name
           const collection = database.collection("users"); // Specify the collection name
    
           // Example: Find all documents in the 'users' collection
           const users = await collection.find().toArray();
           console.log(users);

         } catch (err) {
           console.error("Error connecting to MongoDB", err);
         } finally {
           // Close the connection
           await client.close();
         }
     }

     connectToMongo();

### 2. Using Mongoose (Recommended for easier database modeling)

* Mongoose is an ODM library that simplifies MongoDB operations in Node.js by providing a higher-level abstraction.

**Step 1: Install Mongoose**

    npm install mongoose

**Step 2: Set up Mongoose connection**

    const mongoose = require('mongoose');

    // MongoDB connection URI
    const uri = "mongodb://localhost:27017/test"; // Replace with your MongoDB URI

    mongoose.connect(uri, { useNewUrlParser: true, useUnifiedTopology: true })
      .then(() => {
       console.log("Connected to MongoDB using Mongoose");
    })
    .catch(err => {
     console.error("Error connecting to MongoDB using Mongoose", err);
    });

**Step 3: Create a Mongoose Schema**

    const mongoose = require('mongoose');

    // Define a schema
    const userSchema = new mongoose.Schema({
       name: String,
       email: String,
       age: Number,
    });

    // Create a model based on the schema
    const User = mongoose.model('User', userSchema);

    // Example: Create a new user
    const createUser = async () => {
      const newUser = new User({
        name: 'John Doe',
        email: 'john@example.com',
        age: 30,
      });

      try {
        await newUser.save();
        console.log('User saved:', newUser);
      } catch (err) {
         console.error('Error saving user:', err);
      }
    };

    createUser();

### 3. Starting MongoDB

![image](https://github.com/user-attachments/assets/3d660819-a342-4b90-b48e-66816fb97ce5)


## MySQL

* To connect Node.js to MySQL, we can use a MySQL client for Node.js. The most popular library for this is MySQL2 (a modern, enhanced version of the original MySQL library).

**Step 1: Install MySQL2**

    npm install mysql2

**Step 2: Create the MySQL Connection**

    const mysql = require('mysql2');

    // Create a connection to the database
    const connection = mysql.createConnection({
      host: 'localhost',       // Host of the MySQL server (can be 'localhost' or an IP address)
      user: 'root',            // Your MySQL username
      password: 'password',    // Your MySQL password
      database: 'test_db'      // The database you want to connect to
    });

    // Connect to the MySQL server
    connection.connect((err) => {
      if (err) {
        console.error('Error connecting to MySQL:', err.stack);
        return;
      }
      console.log('Connected to MySQL as id ' + connection.threadId);
    });

    // Example query: Fetching all rows from the "users" table
    connection.query('SELECT * FROM users', (err, results) => {
      if (err) {
        console.error('Query error:', err.stack);
        return;
      }
      console.log('Query results:', results);
    });

    // Close the connection when done

    connection.end();

* mysql2 supports Promises, so you can also use async/await for cleaner asynchronous code.

      const mysql = require('mysql2/promise');

      async function connectToDatabase() {

         try {
          // Create a connection using promise-based API
          const connection = await mysql.createConnection({
          host: 'localhost',
          user: 'root',
          password: 'password',
          database: 'test_db',
        });

        console.log('Connected to MySQL');

        // Example query: Fetching all rows from the "users" table
        const [rows, fields] = await connection.execute('SELECT * FROM users');
        console.log('Query results:', rows);

        // Close the connection
        await connection.end();
      } catch (err) {
          console.error('Error connecting to MySQL:', err.stack);
        }
      }

      connectToDatabase();

* Using Connection Pooling (for better performance in production)

      const mysql = require('mysql2');

      // Create a pool of connections
      const pool = mysql.createPool({
        host: 'localhost',
        user: 'root',
        password: 'password',
        database: 'test_db',
        waitForConnections: true,
        connectionLimit: 10,  // Max number of connections allowed
        queueLimit: 0         // Max number of queued connection requests
      });

      // Querying the pool
      pool.query('SELECT * FROM users', (err, results) => {
        if (err) {
          console.error('Query error:', err.stack);
          return;
        }
        console.log('Query results:', results);
      });

      // Close all connections in the pool
      pool.end();

**Step 3: Start MySQL Server**

![image](https://github.com/user-attachments/assets/a636ef3d-b247-48e0-9f30-ab476feda187)