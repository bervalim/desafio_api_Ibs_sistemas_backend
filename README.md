# desafio_api_Ibs_sistemas_backend

REST API to register people and the addresses linked to them. Built with NestJS, Prisma and PostgreSQL, with JWT authentication, role based permissions, pagination, filters and Swagger documentation.

## Tech stack

- Node.js and TypeScript
- NestJS
- Prisma ORM with PostgreSQL
- Passport JWT for authentication
- bcryptjs for password hashing
- class-validator and class-transformer for request validation
- Swagger for API documentation
- Jest for tests

## Features

- People can register and log in.
- Each person can have several addresses.
- Admins can list all people and all addresses.
- A person can only read, update or delete their own data and addresses, unless they are an admin.
- On registration, the API returns the person's age and the number of days until their next birthday. If the registration happens on the birthday, a congratulation message is included.
- List endpoints support pagination (`page` and `limit`).
- People can be filtered by `sex` and `civilState`. Addresses can be filtered by `zipCode`, `neighborhood`, `city` and `state`.

## API endpoints

| Method | Endpoint | Description | Authentication and authorization |
|---|---|---|---|
| POST | /people | Register a new person | Public |
| POST | /login | Generate an authentication token | Public |
| GET | /people | List all people (paginated) | Admins only |
| GET | /people/:id | Get one person by id | Admins and the account owner |
| GET | /people/:id/addresses | List the addresses of a person | Admins and the account owner |
| PATCH | /people/:id | Update a person | Admins and the account owner |
| DELETE | /people/:id | Delete a person | Admins and the account owner |
| POST | /addresses | Add an address to the logged in person | Authenticated users |
| GET | /addresses | List all addresses (paginated) | Admins only |
| GET | /addresses/:id | Get one address | Admins and the owner of the address |
| PATCH | /addresses/:id | Update an address | Admins and the owner of the address |
| DELETE | /addresses/:id | Delete an address | Admins and the owner of the address |

## Business rules

- Two people cannot register with the same email (returns a conflict error).
- Passwords are hashed with bcryptjs.
- Protected routes expect the token as a Bearer token in the `Authorization` header.
- Deleting a person also deletes their addresses (cascade delete).

## Entity relationship diagram

![DER](./derIBS.png)

## Getting started

Prerequisites: Node.js and a PostgreSQL database.

```bash
git clone https://github.com/bervalim/desafio_api_Ibs_sistemas_backend.git
cd desafio_api_Ibs_sistemas_backend
npm install
```

Create a `.env` file with the variables read by the code:

```
DATABASE_URL=postgres://<username>:<password>@<host>:<port>/<database>
SECRET_KEY=jwt_secret_key
```

Apply the migrations, build and start the server:

```bash
npx prisma migrate dev
npm run build
npm run start:dev
```

The server listens on port 3000. The Swagger documentation is available at `http://localhost:3000/api`.

## Tests

```bash
npm run test
npm run test:e2e
```
