# User Management CRUD Application

This project is a **User Management System** built using **React.js**.  
It allows users to perform **Create, Read, Update, and Delete (CRUD)** operations with a mock backend powered by **json-server**.

The application demonstrates React fundamentals, REST API integration, and component-based architecture.

---

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the React application in development mode.  
Open http://localhost:3000 to view it in the browser.

The page will reload if you make edits.  
Any lint or runtime errors will be displayed in the console.

---

### `npm run dev`

Runs both the frontend and the mock backend concurrently.

- React App → http://localhost:3000  
- JSON Server → http://127.0.0.1:3002  

This command is recommended for full CRUD functionality.

---

### `npm test`

Launches the test runner in interactive watch mode.

---

### `npm run build`

Builds the application for production in the `build` folder.  
It bundles React in production mode and optimizes the build for best performance.

The build is minified and the filenames include hashes.  
Your app is ready to be deployed.

---

### `npm run eject`

**Note: this is a one-way operation. Once you eject, you can’t go back!**

This command gives you full control over configuration files such as Webpack and Babel.  
For most use cases, ejecting is not required.

---

## Project Functionality

- View all users
- Add a new user
- Edit user details
- Delete users
- Client-side routing using React Router
- API integration using Axios

---

## Backend Information

This project uses **json-server** as a mock REST API.

### API Endpoints

- GET `/users` – Fetch all users  
- POST `/users` – Add a new user  
- PUT `/users/:id` – Update a user  
- DELETE `/users/:id` – Delete a user  

Backend data is stored in:

```
src/Database/db.json
```

---

## Learn More

- React: https://reactjs.org/
- React Router: https://reactrouter.com/
- Axios: https://axios-http.com/
- json-server: https://github.com/typicode/json-server

---

## Deployment

Run `npm run build` and deploy the `build` folder using services like Netlify, Vercel, or GitHub Pages.

---

## Author

**Prajwal Thakur**

This project is created for learning and demonstration purposes.
