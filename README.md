# Task Manager API

A RESTful Task Manager API built with Node.js, Express and MongoDB.

## Features
- Create tasks
- View all tasks
- View single task
- Update task status
- Delete tasks
- Filter tasks by status

## Tech Stack
- Node.js
- Express
- MongoDB
- Mongoose

## How to Run
1. Install dependencies  
   npm install  

2. Start MongoDB  
   mongod  

3. Run server  
   npm run dev  

## API Endpoints

POST /api/tasks  
GET /api/tasks  
GET /api/tasks/:id  
PUT /api/tasks/:id  
DELETE /api/tasks/:id  

Filter:
GET /api/tasks?status=completed