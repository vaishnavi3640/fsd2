## Create API using MongoDB and JWT

Build a RESTful API with authentication, task creation, updating, and deletion, all using MongoDB.

Key Features:

1. API with JWT authentication.
2. Full CRUD functionality for tasks.
3. Handling asynchronous database operations.

This practical combines Express.js + MongoDB + Mongoose + JWT Authentication + Task CRUD API.

Step 1: Create Project
mkdir task-api
cd task-api

npm init -y

npm install express mongoose jsonwebtoken bcryptjs dotenv
npm install nodemon -D
Step 2: Project Structure
task-api
│
├── models
│   ├── User.js
│   └── Task.js
│
├── middleware
│   └── auth.js
│
├── routes
│   ├── authRoutes.js
│   └── taskRoutes.js
│
├── .env
├── app.js
└── package.json
Step 3: Create .env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/taskdb
JWT_SECRET=mysecretkey
Step 4: User Model

models/User.js

const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
    username: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true,
        unique: true
    },
    password: {
        type: String,
        required: true
    }
});

module.exports = mongoose.model("User", userSchema);
Step 5: Task Model

models/Task.js

const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema({
    title: {
        type: String,
        required: true
    },

    description: String,

    status: {
        type: String,
        default: "Pending"
    },

    createdBy: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User"
    }
});

module.exports = mongoose.model("Task", taskSchema);
Step 6: JWT Middleware

middleware/auth.js

const jwt = require("jsonwebtoken");

module.exports = (req, res, next) => {

    const token = req.header("Authorization");

    if (!token) {
        return res.status(401).json({
            message: "Access Denied"
        });
    }

    try {

        const verified = jwt.verify(
            token,
            process.env.JWT_SECRET
        );

        req.user = verified;

        next();

    } catch (err) {

        res.status(400).json({
            message: "Invalid Token"
        });

    }
};
Step 7: Authentication Routes

routes/authRoutes.js

const express = require("express");
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");

const User = require("../models/User");

const router = express.Router();


// REGISTER

router.post("/register", async (req, res) => {

    try {

        const { username, email, password } = req.body;

        const hashPassword =
            await bcrypt.hash(password, 10);

        const user = new User({
            username,
            email,
            password: hashPassword
        });

        await user.save();

        res.json({
            message: "User Registered"
        });

    } catch (err) {

        res.status(500).json({
            error: err.message
        });

    }

});


// LOGIN

router.post("/login", async (req, res) => {

    try {

        const { email, password } = req.body;

        const user = await User.findOne({ email });

        if (!user) {

            return res.status(400).json({
                message: "User Not Found"
            });

        }

        const validPassword =
            await bcrypt.compare(
                password,
                user.password
            );

        if (!validPassword) {

            return res.status(400).json({
                message: "Wrong Password"
            });

        }

        const token = jwt.sign(
            { id: user._id },
            process.env.JWT_SECRET,
            { expiresIn: "1h" }
        );

        res.json({
            token
        });

    } catch (err) {

        res.status(500).json({
            error: err.message
        });

    }

});

module.exports = router;
Step 8: Task CRUD Routes

routes/taskRoutes.js

const express = require("express");

const Task = require("../models/Task");

const auth = require("../middleware/auth");

const router = express.Router();


// CREATE

router.post("/", auth, async (req, res) => {

    try {

        const task = new Task({
            title: req.body.title,
            description: req.body.description,
            createdBy: req.user.id
        });

        await task.save();

        res.json(task);

    } catch (err) {

        res.status(500).json({
            error: err.message
        });

    }

});


// READ

router.get("/", auth, async (req, res) => {

    const tasks = await Task.find({
        createdBy: req.user.id
    });

    res.json(tasks);

});


// UPDATE

router.put("/:id", auth, async (req, res) => {

    const task = await Task.findByIdAndUpdate(
        req.params.id,
        req.body,
        { new: true }
    );

    res.json(task);

});


// DELETE

router.delete("/:id", auth, async (req, res) => {

    await Task.findByIdAndDelete(
        req.params.id
    );

    res.json({
        message: "Task Deleted"
    });

});

module.exports = router;
Step 9: Main Server File

app.js

const express = require("express");
const mongoose = require("mongoose");
const dotenv = require("dotenv");

dotenv.config();

const app = express();

app.use(express.json());


// MongoDB Connection

mongoose.connect(
    process.env.MONGO_URI
)
.then(() => {
    console.log("MongoDB Connected");
})
.catch(err => {
    console.log(err);
});


// Routes

app.use(
    "/api/auth",
    require("./routes/authRoutes")
);

app.use(
    "/api/tasks",
    require("./routes/taskRoutes")
);


app.listen(process.env.PORT, () => {

    console.log(
        `Server Running on Port ${process.env.PORT}`
    );

});
Step 10: Run Project
node app.js

Output:

MongoDB Connected
Server Running on Port 3000
API Testing (Postman)
1. Register User

POST

http://localhost:3000/api/auth/register

Body:

{
  "username":"vaishnavi",
  "email":"vaishnavi@gmail.com",
  "password":"123456"
}

Response:

{
  "message":"User Registered"
}
2. Login

POST

http://localhost:3000/api/auth/login

Body:

{
  "email":"vaishnavi@gmail.com",
  "password":"123456"
}

Response:

{
  "token":"eyJhbGc..."
}

Copy this token.

3. Create Task

POST

http://localhost:3000/api/tasks

Headers:

Authorization: TOKEN_HERE

Body:

{
  "title":"Node Assignment",
  "description":"Complete JWT API"
}
4. Get Tasks

GET

http://localhost:3000/api/tasks

Headers:

Authorization: TOKEN_HERE
5. Update Task

PUT

http://localhost:3000/api/tasks/TASK_ID

Body:

{
  "status":"Completed"
}
6. Delete Task

DELETE

http://localhost:3000/api/tasks/TASK_ID

Response:

{
  "message":"Task Deleted"
}
Viva Questions & Answers

Q1. What is JWT?
JWT (JSON Web Token) is a token used for authentication and authorization.

Q2. Why use bcrypt?
To hash passwords before storing them in MongoDB.

Q3. What is Middleware?
A function executed between request and response.

Q4. Why Mongoose?
To interact with MongoDB using schemas and models.

Q5. What is async/await?
Used to handle asynchronous database operations without callback hell.

Q6. What are CRUD operations?
Create, Read, Update, Delete.

This implementation satisfies all three requirements: JWT Authentication, Full Task CRUD, and Asynchronous MongoDB Operations.

for this we have to have mongo compass on pc right from there we are supposed to take the api 

Yes. For this practical, you need MongoDB running on your computer.

There are two common ways:

Option 1: MongoDB Community Server + MongoDB Compass (Most Common for College Practicals)
Install MongoDB Community Server.
Install MongoDB Compass (GUI to view databases).
Start MongoDB service.
Connect Compass using:
mongodb://127.0.0.1:27017
In your code:
mongoose.connect("mongodb://127.0.0.1:27017/taskdb");

When you register users or create tasks through the API, MongoDB automatically creates the taskdb database and stores data there.

Flow:

Postman
   ↓
Express API
   ↓
Mongoose
   ↓
MongoDB Database
   ↓
View data in MongoDB Compass
Option 2: MongoDB Atlas (Cloud)

Instead of storing data on your PC, you can create a free cluster on MongoDB Atlas and use the connection string:

mongoose.connect(
"mongodb+srv://username:password@cluster.mongodb.net/taskdb"
);

This is useful if your practical specifically asks for cloud MongoDB.

For Viva

If the examiner asks:

"Why do we need MongoDB Compass?"

Answer:

MongoDB Compass is a graphical interface for MongoDB. It helps us view, insert, update, and delete documents visually, while the actual database operations in the application are performed through Mongoose and MongoDB.

"Does the API come from MongoDB Compass?"

Answer:

No. The API is created using Express.js. MongoDB only stores the data. Express handles requests, Mongoose communicates with MongoDB, and Compass is used to view the stored data.

So for your practical:

Express = Creates API
JWT = Authentication
Mongoose = Connects API to MongoDB
MongoDB = Stores data
MongoDB Compass = Visual tool to see the data
i dont know how to generate api and use mongodb

That's completely normal when you're starting out. Think of it this way:

What is an API?

An API is simply a URL that your Express server creates.

Example:

POST http://localhost:3000/api/tasks
GET  http://localhost:3000/api/tasks

These URLs are your API endpoints.

Step 1: Install MongoDB

Download and install:

MongoDB Community Server
MongoDB Compass

After installation, open Compass and connect using:

mongodb://127.0.0.1:27017

If it connects successfully, MongoDB is running.

Step 2: Create Project

Open terminal:

mkdir task-api
cd task-api

npm init -y

npm install express mongoose
Step 3: Create app.js
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/taskdb")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

app.listen(3000, () => {
    console.log("Server Running");
});

Run:

node app.js

Output:

MongoDB Connected
Server Running

Now Express and MongoDB are connected.

Step 4: Create Task Model

Create folder:

models

Create:

models/Task.js
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema({
    title: String,
    description: String
});

module.exports = mongoose.model("Task", taskSchema);
Step 5: Create API

Add to app.js:

const Task = require("./models/Task");
Create Task API
app.post("/tasks", async (req, res) => {

    const task = new Task({
        title: req.body.title,
        description: req.body.description
    });

    await task.save();

    res.json(task);
});

This creates the API:

POST http://localhost:3000/tasks
Step 6: Test API

Install Postman or use VS Code Thunder Client.

Send:

POST http://localhost:3000/tasks

Body → JSON

{
    "title":"Study Node",
    "description":"Learn MongoDB"
}

Response:

{
    "_id":"686...",
    "title":"Study Node",
    "description":"Learn MongoDB"
}
Step 7: Check MongoDB Compass

Refresh Compass.

You will see:

taskdb
 └── tasks
      └── document

Document:

{
  "_id": "...",
  "title": "Study Node",
  "description": "Learn MongoDB"
}

The API inserted data into MongoDB.

Step 8: Get All Tasks API
app.get("/tasks", async (req, res) => {

    const tasks = await Task.find();

    res.json(tasks);

});

URL:

GET http://localhost:3000/tasks

Response:

[
  {
    "_id":"1",
    "title":"Study Node",
    "description":"Learn MongoDB"
  }
]
What happens behind the scenes?
Postman
   ↓
HTTP Request
   ↓
Express API (/tasks)
   ↓
Mongoose
   ↓
MongoDB Database
   ↓
Response back to Postman

For your practical exam, first make sure you can:

Connect Express to MongoDB.
Create a model.
Create a POST API.
Test it in Postman.
See the data appear in MongoDB Compass.

## Using Express and MongoDB create CRUD operations

Build a task management system that stores tasks in MongoDB. Use Mongoose to define schemas and interact with the database.

Key Features:

1. Add tasks with details like task name, priority, and due date.
2. Update task details and mark tasks as completed.
3. Delete tasks when they are no longer needed.
4. Use pagination and search filters to find tasks by priority or due date.

For your practical/viva, a complete Express + MongoDB + Mongoose CRUD Task Management System can be implemented as follows.

Step 1: Create Project
mkdir task-manager
cd task-manager

npm init -y

npm install express mongoose
Step 2: Project Structure
task-manager/
│
├── app.js
├── models/
│   └── Task.js
│
└── package.json
Step 3: Create Mongoose Schema
models/Task.js
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema({
    taskName: {
        type: String,
        required: true
    },
    priority: {
        type: String,
        enum: ["Low", "Medium", "High"],
        required: true
    },
    dueDate: {
        type: Date,
        required: true
    },
    completed: {
        type: Boolean,
        default: false
    }
}, { timestamps: true });

module.exports = mongoose.model("Task", taskSchema);
Step 4: Create Express Server
app.js
const express = require("express");
const mongoose = require("mongoose");
const Task = require("./models/Task");

const app = express();

app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/taskdb")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));
Step 5: CREATE Task
POST /tasks
app.post("/tasks", async (req, res) => {
    try {
        const task = new Task(req.body);

        await task.save();

        res.status(201).json({
            success: true,
            data: task
        });

    } catch (error) {
        res.status(400).json({
            success: false,
            message: error.message
        });
    }
});
Request Body
{
  "taskName": "Complete Assignment",
  "priority": "High",
  "dueDate": "2026-06-20"
}
Step 6: READ All Tasks
GET /tasks
app.get("/tasks", async (req, res) => {
    try {
        const tasks = await Task.find();

        res.json({
            success: true,
            count: tasks.length,
            data: tasks
        });

    } catch (error) {
        res.status(500).json({
            success: false,
            message: error.message
        });
    }
});
Step 7: READ Single Task
GET /tasks/:id
app.get("/tasks/:id", async (req, res) => {
    try {
        const task = await Task.findById(req.params.id);

        if (!task) {
            return res.status(404).json({
                success: false,
                message: "Task not found"
            });
        }

        res.json({
            success: true,
            data: task
        });

    } catch (error) {
        res.status(500).json({
            success: false,
            message: error.message
        });
    }
});
Step 8: UPDATE Task
PUT /tasks/:id
app.put("/tasks/:id", async (req, res) => {
    try {

        const task = await Task.findByIdAndUpdate(
            req.params.id,
            req.body,
            {
                new: true,
                runValidators: true
            }
        );

        if (!task) {
            return res.status(404).json({
                success: false,
                message: "Task not found"
            });
        }

        res.json({
            success: true,
            data: task
        });

    } catch (error) {
        res.status(400).json({
            success: false,
            message: error.message
        });
    }
});
Example Request
{
  "priority": "Medium",
  "completed": true
}
Step 9: DELETE Task
DELETE /tasks/:id
app.delete("/tasks/:id", async (req, res) => {
    try {

        const task = await Task.findByIdAndDelete(req.params.id);

        if (!task) {
            return res.status(404).json({
                success: false,
                message: "Task not found"
            });
        }

        res.json({
            success: true,
            message: "Task deleted successfully"
        });

    } catch (error) {
        res.status(500).json({
            success: false,
            message: error.message
        });
    }
});
Step 10: Pagination and Search Filters
GET /tasks?page=1&limit=5&priority=High
app.get("/search/tasks", async (req, res) => {

    try {

        const page = parseInt(req.query.page) || 1;
        const limit = parseInt(req.query.limit) || 5;

        const skip = (page - 1) * limit;

        let filter = {};

        if (req.query.priority) {
            filter.priority = req.query.priority;
        }

        if (req.query.dueDate) {
            filter.dueDate = req.query.dueDate;
        }

        const tasks = await Task.find(filter)
            .skip(skip)
            .limit(limit);

        res.json({
            success: true,
            page,
            limit,
            count: tasks.length,
            data: tasks
        });

    } catch (error) {
        res.status(500).json({
            success: false,
            message: error.message
        });
    }
});
Step 11: Start Server
const PORT = 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
Final app.js (Complete)
const express = require("express");
const mongoose = require("mongoose");
const Task = require("./models/Task");

const app = express();

app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/taskdb")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

// Create
app.post("/tasks", async (req, res) => {
    const task = await Task.create(req.body);
    res.status(201).json(task);
});

// Read All
app.get("/tasks", async (req, res) => {
    const tasks = await Task.find();
    res.json(tasks);
});

// Read One
app.get("/tasks/:id", async (req, res) => {
    const task = await Task.findById(req.params.id);
    res.json(task);
});

// Update
app.put("/tasks/:id", async (req, res) => {
    const task = await Task.findByIdAndUpdate(
        req.params.id,
        req.body,
        { new: true }
    );
    res.json(task);
});

// Delete
app.delete("/tasks/:id", async (req, res) => {
    await Task.findByIdAndDelete(req.params.id);
    res.json({ message: "Deleted Successfully" });
});

app.listen(3000, () => {
    console.log("Server Running on Port 3000");
});
Viva Questions & Answers

Q1. What is Mongoose?
Mongoose is an ODM (Object Data Modeling) library used to interact with MongoDB through Node.js.

Q2. What is a Schema?
A schema defines the structure of documents in a MongoDB collection.

Q3. What is a Model?
A model is a class created from a schema that allows CRUD operations.

Q4. What is Pagination?
Pagination divides records into pages using skip() and limit().

Q5. What is findByIdAndUpdate()?
It updates a document using its MongoDB _id.

Q6. Difference between MongoDB and MySQL?

MongoDB → NoSQL, document-based.
MySQL → Relational, table-based.

Q7. What does express.json() do?
It converts incoming JSON request data into JavaScript objects.

This practical covers all required features: Create, Read, Update, Delete, Search Filter, Pagination, Express, MongoDB, and Mongoose.

## Using Express create RESTful API which sends response in Json formate

Develop a RESTful API for managing employee information. The API will allow the creation, retrieval, updating, and deletion of employee records.

Key Features:

1. Implement full CRUD operations for employee management (Create, Read, Update, Delete).
2. API should return JSON responses and handle validation errors.

For your practical/viva exam, a complete Express RESTful API for Employee Management can be implemented as follows.

Step 1: Create Project
mkdir employee-api
cd employee-api

npm init -y

npm install express
Step 2: Create app.js
const express = require("express");
const app = express();

app.use(express.json());

// In-memory employee storage
let employees = [
    {
        id: 1,
        name: "John",
        position: "Developer",
        salary: 50000
    }
];


// CREATE Employee
app.post("/employees", (req, res) => {
    const { id, name, position, salary } = req.body;

    if (!id || !name || !position || !salary) {
        return res.status(400).json({
            success: false,
            message: "All fields are required"
        });
    }

    employees.push({ id, name, position, salary });

    res.status(201).json({
        success: true,
        message: "Employee added successfully",
        data: employees
    });
});


// READ All Employees
app.get("/employees", (req, res) => {
    res.json({
        success: true,
        data: employees
    });
});


// READ Single Employee
app.get("/employees/:id", (req, res) => {
    const id = parseInt(req.params.id);

    const employee = employees.find(emp => emp.id === id);

    if (!employee) {
        return res.status(404).json({
            success: false,
            message: "Employee not found"
        });
    }

    res.json({
        success: true,
        data: employee
    });
});


// UPDATE Employee
app.put("/employees/:id", (req, res) => {
    const id = parseInt(req.params.id);

    const employee = employees.find(emp => emp.id === id);

    if (!employee) {
        return res.status(404).json({
            success: false,
            message: "Employee not found"
        });
    }

    employee.name = req.body.name || employee.name;
    employee.position = req.body.position || employee.position;
    employee.salary = req.body.salary || employee.salary;

    res.json({
        success: true,
        message: "Employee updated successfully",
        data: employee
    });
});


// DELETE Employee
app.delete("/employees/:id", (req, res) => {
    const id = parseInt(req.params.id);

    const index = employees.findIndex(emp => emp.id === id);

    if (index === -1) {
        return res.status(404).json({
            success: false,
            message: "Employee not found"
        });
    }

    employees.splice(index, 1);

    res.json({
        success: true,
        message: "Employee deleted successfully"
    });
});


const PORT = 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
Step 3: Run Application
node app.js

Output:

Server running on port 3000
Testing Using Postman
1. Create Employee

POST

http://localhost:3000/employees

JSON Body:

{
  "id": 2,
  "name": "Vaishnavi",
  "position": "Manager",
  "salary": 60000
}

Response:

{
  "success": true,
  "message": "Employee added successfully",
  "data": [...]
}
2. Get All Employees

GET

http://localhost:3000/employees
3. Get Single Employee

GET

http://localhost:3000/employees/2
4. Update Employee

PUT

http://localhost:3000/employees/2

JSON Body:

{
  "position": "Senior Manager",
  "salary": 80000
}
5. Delete Employee

DELETE

http://localhost:3000/employees/2
Viva Questions & Answers
What is REST API?

REST (Representational State Transfer) is an architectural style used to create web services that communicate using HTTP methods.

What is Express.js?

Express.js is a Node.js framework used for building web applications and APIs.

Which HTTP methods are used in CRUD?
CRUD	HTTP Method
Create	POST
Read	GET
Update	PUT
Delete	DELETE
Why use express.json()?

It converts incoming JSON request data into JavaScript objects accessible through req.body.

What is req.params?

It is used to access route parameters.

Example:

req.params.id

for route:

/employees/:id
What is Status Code 200?

Request successful.

What is Status Code 201?

Resource created successfully.

What is Status Code 400?

Bad Request (validation error).

What is Status Code 404?

Resource not found.

This implementation satisfies all requirements:
✅ RESTful API
✅ Full CRUD Operations
✅ JSON Responses
✅ Validation Error Handling
✅ Express.js Framework Usage

http://localhost:3000/employees/2             {"success":false,"message":"Employee not found"}

That response means employee ID 2 does not exist in your employees array.

Check the current data first:

GET http://localhost:3000/employees

You will probably see something like:

[
  {
    "id": 1,
    "name": "John",
    "position": "Developer",
    "salary": 50000
  }
]

In that case:

GET http://localhost:3000/employees/1

will work, but

GET http://localhost:3000/employees/2

returns:

{
  "success": false,
  "message": "Employee not found"
}

because employee 2 hasn't been created yet.

Create Employee 2 First

Send a POST request:

POST http://localhost:3000/employees

Body:

{
  "id": 2,
  "name": "Vaishnavi",
  "position": "Manager",
  "salary": 60000
}

After that:

GET http://localhost:3000/employees/2

should return:

{
  "success": true,
  "data": {
    "id": 2,
    "name": "Vaishnavi",
    "position": "Manager",
    "salary": 60000
  }
}

If it still doesn't work, send me:

The output of GET /employees
Your app.js code
The exact request you're making in Postman/browser

## Using Express create form for input and submit data

Create an Express application that handles customer feedback. The app should allow customers to submit feedback via a form. The feedback will be stored in a simple in-memory structure, and an administrator should be able to view, edit, or delete feedback.

Key Features:

1. A customer-facing feedback form for input.
2. Admin routes for viewing all feedback submissions.
3. Update and delete feedback functionalities for admin.                                    tell me what to do each and every step

Since you're preparing for a practical/viva and mentioned you're at a beginner level, I'll explain every step from creating the project to running it.

What We Are Building

A Customer Feedback System using Express.js.

Customer can:

✅ Submit feedback through a form

Admin can:

✅ View all feedback

✅ Edit feedback

✅ Delete feedback

We'll store data in an array (in-memory storage).

Step 1: Create Project Folder

Create a folder:

feedback-app

Open it in VS Code.

Step 2: Initialize Node Project

Open terminal:

npm init -y

This creates:

package.json
Step 3: Install Express
npm install express
Step 4: Create Files

Create:

feedback-app
│
├── app.js
└── views
    ├── form.html
    └── admin.html
Step 5: Write app.js
const express = require("express");

const app = express();
const PORT = 3000;

// Middleware
app.use(express.urlencoded({ extended: true }));

// In-memory storage
let feedbacks = [];

// Customer Form
app.get("/", (req, res) => {
    res.sendFile(__dirname + "/views/form.html");
});

// Submit Feedback
app.post("/submit", (req, res) => {

    const { name, message } = req.body;

    feedbacks.push({
        id: Date.now(),
        name,
        message
    });

    res.send("Feedback Submitted Successfully!");
});

// Admin View
app.get("/admin", (req, res) => {

    let html = "<h1>All Feedbacks</h1>";

    feedbacks.forEach(f => {

        html += `
        <p>
        <b>${f.name}</b> :
        ${f.message}

        <a href="/edit/${f.id}">Edit</a>

        <a href="/delete/${f.id}">
        Delete
        </a>
        </p>
        `;
    });

    res.send(html);
});

// Edit Page
app.get("/edit/:id", (req, res) => {

    const id = Number(req.params.id);

    const feedback = feedbacks.find(
        f => f.id === id
    );

    if (!feedback) {
        return res.send("Feedback Not Found");
    }

    res.send(`
    <form method="POST"
    action="/update/${feedback.id}">

        Name:
        <input type="text"
        name="name"
        value="${feedback.name}">

        <br><br>

        Feedback:
        <input type="text"
        name="message"
        value="${feedback.message}">

        <br><br>

        <button type="submit">
        Update
        </button>

    </form>
    `);
});

// Update Feedback
app.post("/update/:id", (req, res) => {

    const id = Number(req.params.id);

    const feedback = feedbacks.find(
        f => f.id === id
    );

    if (feedback) {

        feedback.name = req.body.name;
        feedback.message = req.body.message;
    }

    res.redirect("/admin");
});

// Delete Feedback
app.get("/delete/:id", (req, res) => {

    const id = Number(req.params.id);

    feedbacks = feedbacks.filter(
        f => f.id !== id
    );

    res.redirect("/admin");
});

// Start Server
app.listen(PORT, () => {
    console.log(
        `Server running on port ${PORT}`
    );
});
Step 6: Create form.html

Inside views folder:

<!DOCTYPE html>
<html>

<head>
    <title>Feedback Form</title>
</head>

<body>

<h1>Customer Feedback Form</h1>

<form action="/submit" method="POST">

    Name:
    <input type="text" name="name" required>

    <br><br>

    Feedback:
    <textarea name="message" required></textarea>

    <br><br>

    <button type="submit">
        Submit Feedback
    </button>

</form>

</body>
</html>
Step 7: Run Application

Terminal:

node app.js

Output:

Server running on port 3000
Step 8: Test Routes
Open Form
http://localhost:3000

Fill form and submit.

View All Feedback
http://localhost:3000/admin

Example:

Vaishnavi : Excellent Service

Edit  Delete
Edit Feedback

Click:

Edit

or

http://localhost:3000/edit/ID

Update details.

Delete Feedback

Click:

Delete

Feedback gets removed.

Viva Questions & Answers
1. What is Express?

Express is a Node.js framework used to create web applications and APIs.

2. What is Middleware?

Functions executed before request reaches the route.

Example:

app.use(express.urlencoded({extended:true}));
3. Why use express.urlencoded()?

To read form data sent from HTML forms.

4. Difference between GET and POST?
GET	POST
Fetch data	Send data
Visible in URL	Hidden in Body
5. What is req.body?

Contains form data submitted by the user.

6. What is req.params?

Contains URL parameters.

Example:

/edit/:id
7. What is res.send()?

Sends response to browser.

8. What is res.redirect()?

Redirects user to another route.

9. What is app.listen()?

Starts the server.

10. Why is this called In-Memory Storage?

Because data is stored in:

let feedbacks = [];

and gets deleted when the server stops.

This is the simplest version that is usually expected in a BCA Express practical exam and demonstrates all CRUD operations (Create, Read, Update, Delete).

we didnt create admin.html

Good catch. In the code I gave, admin.html is actually not used.

The /admin route dynamically generates HTML using:

app.get("/admin", (req, res) => {

    let html = "<h1>All Feedbacks</h1>";

    feedbacks.forEach(f => {
        html += `
        <p>
        <b>${f.name}</b> :
        ${f.message}

        <a href="/edit/${f.id}">Edit</a>
        <a href="/delete/${f.id}">Delete</a>
        </p>
        `;
    });

    res.send(html);
});

So Express creates the admin page on the fly, and admin.html is not required.

Option 1 (Simpler - Recommended for Practical)

Keep only:

feedback-app
│
├── app.js
└── views
    └── form.html

Delete admin.html.

Option 2 (Use admin.html as the Question Suggests)

If your teacher specifically wants a separate admin page, create:

admin.html
<!DOCTYPE html>
<html>
<head>
    <title>Admin Panel</title>
</head>
<body>

<h1>Admin Panel</h1>

<div id="feedbacks">
    Feedback records will be displayed here.
</div>

</body>
</html>

Then in Express:

app.get("/admin", (req, res) => {
    res.sendFile(__dirname + "/views/admin.html");
});

But then you'll need additional techniques (templates like EJS or client-side JavaScript) to actually display the feedback data.

For Viva

If the examiner asks:

"Why didn't you create admin.html?"

Answer:

"I generated the admin page dynamically using res.send() inside the /admin route, so a separate admin.html file was not necessary."

That's a perfectly valid Express solution.

found 0 vulnerabilities
PS D:\feedback-app> node app.js
Server running on port 3000

Great! 🎉

Your server is running successfully:

Server running on port 3000

Now test the application.

1. Open the Feedback Form

In your browser, go to:

http://localhost:3000

You should see:

Customer Feedback Form
Name field
Feedback field
Submit button
2. Submit Feedback

Example:

Name: Vaishnavi
Feedback: Very good service

Click Submit Feedback.

You should get:

Feedback Submitted Successfully!
3. View All Feedback

Open:

http://localhost:3000/admin

You should see something like:

Vaishnavi : Very good service

Edit  Delete
4. Test Edit

Click Edit.

Change the feedback.

Click Update.

You should be redirected back to:

/admin

and see the updated feedback.

5. Test Delete

Click Delete.

The feedback should disappear from the admin page.

If Any Error Appears

Send me:

The full error message from the terminal.
Your app.js code.

## CRUD with JSON File using Filesystem Module (fs)

Build a command-line task manager application that allows the user to add, view, edit, and delete tasks. Store task data in a JSON file and implement asynchronous operations using Node.js.

Key Features:

1. Create tasks with a title and description.
2. List all tasks stored in the JSON file.
3. Update a task's status to "completed."
4. Delete a task.
5. Save and load tasks from a JSON file.                  how to run this

Since you're preparing for a viva/practical and are at a beginner level, here's the exact process to run the Task Manager project.

Step 1: Install Node.js

Download and install Node.js from:

Node.js Official Website

Check installation:

node -v
npm -v

If version numbers appear, Node.js is installed.

Step 2: Create Project Folder

Create a folder:

TaskManager

Open it in VS Code.

Create two files:

taskManager.js
tasks.json
Step 3: Initialize JSON File

Inside tasks.json write:

[]

This means no tasks are stored initially.

Step 4: Write Code

Example command to add a task:

const fs = require("fs").promises;

async function addTask(title, description) {
    try {
        const data = await fs.readFile("tasks.json", "utf8");
        const tasks = JSON.parse(data);

        tasks.push({
            title,
            description,
            status: "Pending"
        });

        await fs.writeFile(
            "tasks.json",
            JSON.stringify(tasks, null, 2)
        );

        console.log("Task Added Successfully");
    } catch (err) {
        console.log(err);
    }
}

addTask("Study NodeJS", "Prepare for Practical");
Step 5: Run Program

Open Terminal in VS Code.

Run:

node taskManager.js

Output:

Task Added Successfully
Step 6: Check JSON File

After execution, tasks.json becomes:

[
  {
    "title": "Study NodeJS",
    "description": "Prepare for Practical",
    "status": "Pending"
  }
]
Step 7: Common Commands
Run Program
node taskManager.js
Create New File
touch tasks.json

(Linux/Mac)

Check Files
dir

(Windows)

ls

(Linux/Mac)

Viva Question

Q: How do you execute a Node.js file?

Answer:

node filename.js

Example:

node taskManager.js

This starts the Node.js runtime and executes the JavaScript code inside the file.

For practical exams, the examiner may also ask:

How to add a task?
How to display all tasks?
How to update task status?
How to delete a task?
How fs.readFile() and fs.writeFile() work?

We can practice all of these one by one exactly as they may be asked in your viva.

The tasks.json content you pasted is not valid JSON. It appears to have extra brackets and braces:

[]  {
    "title": "Study Node",
    "description": "Learn fs module",
    "status": "pending"
  }
]}
]

A JSON file for tasks should look like this:

[
  {
    "title": "Study Node",
    "description": "Learn fs module",
    "status": "pending"
  }
]
What each symbol means
[

Starts an array (list of tasks).

{

Starts an object (one task).

}

Ends the task object.

]

Ends the array.

Why your program may not work

Node.js uses:

JSON.parse(data)

to read the file. If the JSON format is incorrect, you'll get an error like:

SyntaxError: Unexpected token
Fix
Open tasks.json.
Delete everything.
Paste:
[
  {
    "title": "Study Node",
    "description": "Learn fs module",
    "status": "pending"
  }
]
Save the file.
Run again:
node app.js

If you share your complete app.js, I can verify whether your Add, View, Update, and Delete functions are all correct for the practical exam and explain them line by line for viva questions.

[
    {
    "title": "Assignment",
    "description": "Complete practical",
    "status": "pending"
  }
]

Your tasks.json is now correctly formatted ✅

[
  {
    "title": "Assignment",
    "description": "Complete practical",
    "status": "pending"
  }
]

This means you currently have 1 task stored.

If you display tasks

The output should be similar to:

Tasks:

Title: Assignment
Description: Complete practical
Status: pending
If you update the task status

After running your update function, the file should become:

[
  {
    "title": "Assignment",
    "description": "Complete practical",
    "status": "completed"
  }
]
If you delete the task

The file should become:

[]

which means there are no tasks left.

Viva Questions

Q: Why do we store tasks in an array?

Answer: Because multiple task objects can be stored in a single list and managed easily.

Q: Why use JSON?

Answer: JSON is lightweight, human-readable, and easy to convert between JavaScript objects and file data.

Q: Which fs methods are used?

Answer:

fs.readFile() → Read data from file.
fs.writeFile() → Write data to file.
JSON.parse() → Convert JSON string to JavaScript object.
JSON.stringify() → Convert JavaScript object to JSON string.

Q: What is the purpose of await?

Answer: It waits for an asynchronous operation (like file reading/writing) to finish before moving to the next line.

Now run:

node app.js

and paste your complete app.js code here. I'll explain every line and prepare the viva questions the examiner is most likely to ask.

how to add task ,delete or update in this

There are two ways to add, update, or delete tasks:

Method 1: Manually edit tasks.json
Add a task
[
  {
    "title": "Assignment",
    "description": "Complete practical",
    "status": "pending"
  },
  {
    "title": "Study Node",
    "description": "Learn fs module",
    "status": "pending"
  }
]

Notice the comma , between the two task objects.

Update a task

Change:

"status": "pending"

to

"status": "completed"

Example:

[
  {
    "title": "Assignment",
    "description": "Complete practical",
    "status": "completed"
  }
]
Delete a task

Remove the task object completely.

[]

means no tasks exist.

Method 2: Using Node.js Functions (Exam Method)
Add Task
async function addTask(title, description) {
    const data = await fs.readFile("tasks.json", "utf8");
    const tasks = JSON.parse(data);

    tasks.push({
        title,
        description,
        status: "pending"
    });

    await fs.writeFile(
        "tasks.json",
        JSON.stringify(tasks, null, 2)
    );

    console.log("Task Added");
}

Call:

addTask("Study Node", "Learn fs module");
Update Task
async function updateTask(title) {
    const data = await fs.readFile("tasks.json", "utf8");
    const tasks = JSON.parse(data);

    const task = tasks.find(t => t.title === title);

    if (task) {
        task.status = "completed";

        await fs.writeFile(
            "tasks.json",
            JSON.stringify(tasks, null, 2)
        );

        console.log("Task Updated");
    } else {
        console.log("Task Not Found");
    }
}

Call:

updateTask("Assignment");
Delete Task
async function deleteTask(title) {
    const data = await fs.readFile("tasks.json", "utf8");
    const tasks = JSON.parse(data);

    const newTasks =
        tasks.filter(t => t.title !== title);

    await fs.writeFile(
        "tasks.json",
        JSON.stringify(newTasks, null, 2)
    );

    console.log("Task Deleted");
}

Call:

deleteTask("Assignment");
How to test in viva/practical

At the bottom of app.js, write only one function call at a time:

Add

addTask("Study Node", "Learn fs module");

Run:

node app.js

Update

updateTask("Study Node");

Run:

node app.js

Delete

deleteTask("Study Node");

Run:

node app.js

This is the exact way most examiners expect you to demonstrate CRUD operations using the fs module.

## Create API using MongoDB and JWT

Build a RESTful API with authentication, task creation, updating, and deletion, all using MongoDB.

Key Features:

1. API with JWT authentication.
2. Full CRUD functionality for tasks.
3. Handling asynchronous database operations.

This practical combines Express.js + MongoDB + Mongoose + JWT Authentication + Task CRUD API.

Step 1: Create Project
mkdir task-api
cd task-api

npm init -y

npm install express mongoose jsonwebtoken bcryptjs dotenv
npm install nodemon -D
Step 2: Project Structure
task-api
│
├── models
│   ├── User.js
│   └── Task.js
│
├── middleware
│   └── auth.js
│
├── routes
│   ├── authRoutes.js
│   └── taskRoutes.js
│
├── .env
├── app.js
└── package.json
Step 3: Create .env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/taskdb
JWT_SECRET=mysecretkey
Step 4: User Model

models/User.js

const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
    username: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true,
        unique: true
    },
    password: {
        type: String,
        required: true
    }
});

module.exports = mongoose.model("User", userSchema);
Step 5: Task Model

models/Task.js

const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema({
    title: {
        type: String,
        required: true
    },

    description: String,

    status: {
        type: String,
        default: "Pending"
    },

    createdBy: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User"
    }
});

module.exports = mongoose.model("Task", taskSchema);
Step 6: JWT Middleware

middleware/auth.js

const jwt = require("jsonwebtoken");

module.exports = (req, res, next) => {

    const token = req.header("Authorization");

    if (!token) {
        return res.status(401).json({
            message: "Access Denied"
        });
    }

    try {

        const verified = jwt.verify(
            token,
            process.env.JWT_SECRET
        );

        req.user = verified;

        next();

    } catch (err) {

        res.status(400).json({
            message: "Invalid Token"
        });

    }
};
Step 7: Authentication Routes

routes/authRoutes.js

const express = require("express");
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");

const User = require("../models/User");

const router = express.Router();


// REGISTER

router.post("/register", async (req, res) => {

    try {

        const { username, email, password } = req.body;

        const hashPassword =
            await bcrypt.hash(password, 10);

        const user = new User({
            username,
            email,
            password: hashPassword
        });

        await user.save();

        res.json({
            message: "User Registered"
        });

    } catch (err) {

        res.status(500).json({
            error: err.message
        });

    }

});


// LOGIN

router.post("/login", async (req, res) => {

    try {

        const { email, password } = req.body;

        const user = await User.findOne({ email });

        if (!user) {

            return res.status(400).json({
                message: "User Not Found"
            });

        }

        const validPassword =
            await bcrypt.compare(
                password,
                user.password
            );

        if (!validPassword) {

            return res.status(400).json({
                message: "Wrong Password"
            });

        }

        const token = jwt.sign(
            { id: user._id },
            process.env.JWT_SECRET,
            { expiresIn: "1h" }
        );

        res.json({
            token
        });

    } catch (err) {

        res.status(500).json({
            error: err.message
        });

    }

});

module.exports = router;
Step 8: Task CRUD Routes

routes/taskRoutes.js

const express = require("express");

const Task = require("../models/Task");

const auth = require("../middleware/auth");

const router = express.Router();


// CREATE

router.post("/", auth, async (req, res) => {

    try {

        const task = new Task({
            title: req.body.title,
            description: req.body.description,
            createdBy: req.user.id
        });

        await task.save();

        res.json(task);

    } catch (err) {

        res.status(500).json({
            error: err.message
        });

    }

});


// READ

router.get("/", auth, async (req, res) => {

    const tasks = await Task.find({
        createdBy: req.user.id
    });

    res.json(tasks);

});


// UPDATE

router.put("/:id", auth, async (req, res) => {

    const task = await Task.findByIdAndUpdate(
        req.params.id,
        req.body,
        { new: true }
    );

    res.json(task);

});


// DELETE

router.delete("/:id", auth, async (req, res) => {

    await Task.findByIdAndDelete(
        req.params.id
    );

    res.json({
        message: "Task Deleted"
    });

});

module.exports = router;
Step 9: Main Server File

app.js

const express = require("express");
const mongoose = require("mongoose");
const dotenv = require("dotenv");

dotenv.config();

const app = express();

app.use(express.json());


// MongoDB Connection

mongoose.connect(
    process.env.MONGO_URI
)
.then(() => {
    console.log("MongoDB Connected");
})
.catch(err => {
    console.log(err);
});


// Routes

app.use(
    "/api/auth",
    require("./routes/authRoutes")
);

app.use(
    "/api/tasks",
    require("./routes/taskRoutes")
);


app.listen(process.env.PORT, () => {

    console.log(
        `Server Running on Port ${process.env.PORT}`
    );

});
Step 10: Run Project
node app.js

Output:

MongoDB Connected
Server Running on Port 3000
API Testing (Postman)
1. Register User

POST

http://localhost:3000/api/auth/register

Body:

{
  "username":"vaishnavi",
  "email":"vaishnavi@gmail.com",
  "password":"123456"
}

Response:

{
  "message":"User Registered"
}
2. Login

POST

http://localhost:3000/api/auth/login

Body:

{
  "email":"vaishnavi@gmail.com",
  "password":"123456"
}

Response:

{
  "token":"eyJhbGc..."
}

Copy this token.

3. Create Task

POST

http://localhost:3000/api/tasks

Headers:

Authorization: TOKEN_HERE

Body:

{
  "title":"Node Assignment",
  "description":"Complete JWT API"
}
4. Get Tasks

GET

http://localhost:3000/api/tasks

Headers:

Authorization: TOKEN_HERE
5. Update Task

PUT

http://localhost:3000/api/tasks/TASK_ID

Body:

{
  "status":"Completed"
}
6. Delete Task

DELETE

http://localhost:3000/api/tasks/TASK_ID

Response:

{
  "message":"Task Deleted"
}
Viva Questions & Answers

Q1. What is JWT?
JWT (JSON Web Token) is a token used for authentication and authorization.

Q2. Why use bcrypt?
To hash passwords before storing them in MongoDB.

Q3. What is Middleware?
A function executed between request and response.

Q4. Why Mongoose?
To interact with MongoDB using schemas and models.

Q5. What is async/await?
Used to handle asynchronous database operations without callback hell.

Q6. What are CRUD operations?
Create, Read, Update, Delete.

This implementation satisfies all three requirements: JWT Authentication, Full Task CRUD, and Asynchronous MongoDB Operations.

for this we have to have mongo compass on pc right from there we are supposed to take the api 

Yes. For this practical, you need MongoDB running on your computer.

There are two common ways:

Option 1: MongoDB Community Server + MongoDB Compass (Most Common for College Practicals)
Install MongoDB Community Server.
Install MongoDB Compass (GUI to view databases).
Start MongoDB service.
Connect Compass using:
mongodb://127.0.0.1:27017
In your code:
mongoose.connect("mongodb://127.0.0.1:27017/taskdb");

When you register users or create tasks through the API, MongoDB automatically creates the taskdb database and stores data there.

Flow:

Postman
   ↓
Express API
   ↓
Mongoose
   ↓
MongoDB Database
   ↓
View data in MongoDB Compass
Option 2: MongoDB Atlas (Cloud)

Instead of storing data on your PC, you can create a free cluster on MongoDB Atlas and use the connection string:

mongoose.connect(
"mongodb+srv://username:password@cluster.mongodb.net/taskdb"
);

This is useful if your practical specifically asks for cloud MongoDB.

For Viva

If the examiner asks:

"Why do we need MongoDB Compass?"

Answer:

MongoDB Compass is a graphical interface for MongoDB. It helps us view, insert, update, and delete documents visually, while the actual database operations in the application are performed through Mongoose and MongoDB.

"Does the API come from MongoDB Compass?"

Answer:

No. The API is created using Express.js. MongoDB only stores the data. Express handles requests, Mongoose communicates with MongoDB, and Compass is used to view the stored data.

So for your practical:

Express = Creates API
JWT = Authentication
Mongoose = Connects API to MongoDB
MongoDB = Stores data
MongoDB Compass = Visual tool to see the data
i dont know how to generate api and use mongodb

That's completely normal when you're starting out. Think of it this way:

What is an API?

An API is simply a URL that your Express server creates.

Example:

POST http://localhost:3000/api/tasks
GET  http://localhost:3000/api/tasks

These URLs are your API endpoints.

Step 1: Install MongoDB

Download and install:

MongoDB Community Server
MongoDB Compass

After installation, open Compass and connect using:

mongodb://127.0.0.1:27017

If it connects successfully, MongoDB is running.

Step 2: Create Project

Open terminal:

mkdir task-api
cd task-api

npm init -y

npm install express mongoose
Step 3: Create app.js
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/taskdb")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

app.listen(3000, () => {
    console.log("Server Running");
});

Run:

node app.js

Output:

MongoDB Connected
Server Running

Now Express and MongoDB are connected.

Step 4: Create Task Model

Create folder:

models

Create:

models/Task.js
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema({
    title: String,
    description: String
});

module.exports = mongoose.model("Task", taskSchema);
Step 5: Create API

Add to app.js:

const Task = require("./models/Task");
Create Task API
app.post("/tasks", async (req, res) => {

    const task = new Task({
        title: req.body.title,
        description: req.body.description
    });

    await task.save();

    res.json(task);
});

This creates the API:

POST http://localhost:3000/tasks
Step 6: Test API

Install Postman or use VS Code Thunder Client.

Send:

POST http://localhost:3000/tasks

Body → JSON

{
    "title":"Study Node",
    "description":"Learn MongoDB"
}

Response:

{
    "_id":"686...",
    "title":"Study Node",
    "description":"Learn MongoDB"
}
Step 7: Check MongoDB Compass

Refresh Compass.

You will see:

taskdb
 └── tasks
      └── document

Document:

{
  "_id": "...",
  "title": "Study Node",
  "description": "Learn MongoDB"
}

The API inserted data into MongoDB.

Step 8: Get All Tasks API
app.get("/tasks", async (req, res) => {

    const tasks = await Task.find();

    res.json(tasks);

});

URL:

GET http://localhost:3000/tasks

Response:

[
  {
    "_id":"1",
    "title":"Study Node",
    "description":"Learn MongoDB"
  }
]
What happens behind the scenes?
Postman
   ↓
HTTP Request
   ↓
Express API (/tasks)
   ↓
Mongoose
   ↓
MongoDB Database
   ↓
Response back to Postman

For your practical exam, first make sure you can:

Connect Express to MongoDB.
Create a model.
Create a POST API.
Test it in Postman.
See the data appear in MongoDB Compass.
