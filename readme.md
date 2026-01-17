For my MongoDB (Mongoose) template visit [this instead](https://github.com/GonzaAhrexd/express-mongodb-typescript-template)  

# TypeScript - Express - Prisma API Template


A minimal TypeScript + Express template for building REST APIs. This repository provides a small starter API (a simple "user" resource) and common configurations for CORS, logging and SQL connection using Prisma.

## Features

- Small, focused TypeScript Express app
- SQL integration via PRISMAA (see env.example)
- CORS configuration and request logging (morgan)
- Example `users` endpoints (GET, POST, PUT, DELETE)

## Tech stack

- Node.js
- TypeScript
- Express
- mysql (Prisma)
- nodemon (development)

## Prerequisites

- Node.js (v22+ recommended)
- npm or yarn
- A running mysql instance 

## Environment variables

Create a `.env` file in the project root with the following variables (examples):

```
corsOrigin = "http://localhost:4200"
PORT = "3000"
DATABASE_URL="mysql://root:@localhost:3306/testing_DB?schema=public"
DATABASE_HOST = "localhost"
DATABASE_USER = "root"
DATABASE_PORT = "3306"
DATABASE_NAME = "testing_DB"
```

Note: the code reads `process.env.corsOrigin` (case-sensitive) for the allowed origin.

## Install

Install dependencies:

```powershell
npm install
```

## Run (development)

Start the app in development mode:

```powershell
npm run dev
```

The `dev` script uses `nodemon` to watch source files. If `nodemon` does not execute TypeScript directly in your environment, run using `ts-node` or adjust the script, for example:

```powershell
npx nodemon --exec "npx ts-node" src/index.ts
```

## Build and Run (production)

Compile TypeScript and run the built code:

```powershell
npx tsc
node dist/index.js
```

## API Endpoints

Base path: `/api/user`

- GET `/api/user` — Get the most recent ping message
- POST `/api/user` — Create a new user. Payload: `{ "name": "...", "email": "...", "dni": "..." }`
- PUT `/api/user/[id]` — Edit the user using the id provided (eg. /user/1). Payload: `{ "message": "..." }`
- DELETE `/api/user/[id]` — Delete the user using the id provided (eg. /user/1)

Example curl (create):

```bash
curl -X POST http://localhost:3000/api/ping \
	-H "Content-Type: application/json" \
	-d '{"message":"Hello from DnD spells API"}'
```

## Project structure

- `src/index.ts` — App entry point
- `src/configs/db.ts` — mysql connection helper using Prisma
- `src/configs/CorsOptions.ts` — CORS options
- `src/types/` - Types options (e.g, `user.ts`) 
- `src/controllers/` — Route controllers (e.g., `user.controller.ts`)
- `src/routes/` — Express routes (e.g., `user.routes.ts`)
- `src/prisma/schema/` — Prisma schemas (e.g., `user.prisma`)

## Contributing

Feel free to open issues or submit pull requests. Keep changes focused and add tests for new behavior.
