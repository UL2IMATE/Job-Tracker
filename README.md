# Job Tracker

Job Tracker is a dashboard for keeping track of job applications. Each entry records the company, position, application date, and status. The available statuses are Pending, Interview, Offer, and Rejected.

The dashboard uses Next.js App Router, React, TypeScript, and Tailwind CSS. Next.js route handlers store application records in the `applications` collection of the `job-tracker` MongoDB database.

## Local setup

You'll need Node.js 24 or later, npm, and access to a local MongoDB server or a MongoDB Atlas cluster.

1. Clone the repository and install dependencies.

   ```sh
   git clone https://github.com/UL2IMATE/Job-Tracker.git
   cd Job-Tracker
   npm ci
   ```

2. Create a `.env.local` file in the project root. For a local MongoDB server on the default port, use the example below. For Atlas, use your cluster connection string and make sure your database user can read and write to the `job-tracker` database.

   ```dotenv
   MONGODB_URI=mongodb://127.0.0.1:27017
   ```

3. Start the development server with `npm run dev` and open [http://localhost:3000](http://localhost:3000).

If PowerShell blocks `npm.ps1`, use `npm.cmd` in the commands above.

## Application API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/applications` | List applications |
| `POST` | `/api/applications` | Add an application |
| `PATCH` | `/api/applications/<id>` | Update an application by its MongoDB ID |
| `DELETE` | `/api/applications/<id>` | Delete an application by its MongoDB ID |

Send `company`, `position`, `status`, and `dateApplied` in the JSON body for create and update requests. Use `pending`, `interview`, `offer`, or `rejected` for `status` and `YYYY-MM-DD` for `dateApplied`.

## Current limitations

- The dashboard summary cards display placeholder counts.
- Editing can report “Application not found” after MongoDB has saved the update. Reload the dashboard to see the saved record.

## npm scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Run ESLint |
| `npm run build` | Create a production build |
| `npm start` | Serve a completed production build |
