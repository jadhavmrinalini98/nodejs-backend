# nodejs-backend

An Express and MongoDB API for practicing user registration, JWT login, and role-based access. Mongoose stores users in MongoDB, and bcrypt hashes passwords before they are saved.

## Run locally

You’ll need Node.js 20.19 or newer, npm, and access to a MongoDB instance or Atlas cluster.

1. Install dependencies from the project root.

   ```bash
   npm ci
   ```

2. Create a `.env` file in the project root with your own values.

   ```dotenv
   PORT=7001
   CONNECTION_STRING=mongodb://127.0.0.1:27017/nodejs_backend
   JWT_SECRET=replace-with-a-long-random-secret
   ```

   The MongoDB URL above is for a local instance. Use your Atlas connection string if you’re using Atlas. Keep `.env` out of Git.

3. Start the development server.

   ```bash
   npm run dev
   ```

   With the settings above, the API is available at `http://localhost:7001`. If you omit `PORT`, the app uses `7002`.

## API routes

| Method | Path | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET | `/api/users/admin` | Admin |
| GET | `/api/users/manager` | Admin or manager |
| GET | `/api/users/user` | Admin, manager, or user |

## Try it in Postman

1. Send `POST /api/auth/register` with **Body → raw → JSON**. Use a new username for each test account.

   ```json
   {
     "username": "demo-user",
     "password": "example-password",
     "role": "user"
   }
   ```

   A successful registration returns `201 Created`.

2. Send `POST /api/auth/login` with the same `username` and `password`. A successful login returns `200 OK` and a `token` that expires after one hour.
3. Send `GET /api/users/user`. In **Authorization → Bearer Token**, paste the token value. Postman adds the `Bearer` prefix. A valid token with an allowed role returns `200 OK`. A valid token with a role that lacks access returns `403 Forbidden`.

This project is a local learning demo. Registration accepts the role supplied in the request. Before deploying publicly, assign roles on the server and restrict who can grant privileged roles.
