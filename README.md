# Elastos Library

Elastos is a personal library web app for keeping a collection of books in one
place. Create an account, browse your books, and add, update, or remove book
entries.

## Features

- Sign up and log in to your library
- View your books and their details
- Add books with bibliographic details, including authors, ISBN, publisher,
  publication date, page count, cover image URL, and description
- Update or delete a book
- Responsive interface built with Next.js and Tailwind CSS

## Tech stack

- [Next.js](https://nextjs.org/) 16 with the App Router
- [React](https://react.dev/) 19 and [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/) 4
- A separate HTTP API for authentication and book data

## Getting started

### Requirements

- Node.js and npm
- The Elastos API running locally or at a reachable URL

### Install and run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### API configuration

The frontend uses `NEXT_PUBLIC_API_URL` as the base URL for authentication and
book requests. Create a `.env.local` file in the project root to point it at
your API:

```env
NEXT_PUBLIC_API_URL=http://localhost:8080
```

If this variable is not set, requests use `http://localhost:8080`. The book
service also accepts `NEXT_PUBLIC_API_BASE_URL` as a fallback. Because the
frontend makes these requests in the browser, configure the API to allow
requests from the frontend's origin.

The Erastos backend source code is available in the
[erastos-backend repository](https://github.com/Sylvester009/erastos-backend).

The API is expected to provide:

- `POST /auth/register` for account creation
- `POST /auth/login` for login; the response includes a token, username, and
  user ID
- Authenticated book endpoints: `GET` and `POST /books`, and `GET`, `PUT`, and
  `DELETE /books/{id}`

Book requests use a bearer token returned by the login endpoint.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## App routes

| Route | Description |
| --- | --- |
| `/` | View your library |
| `/signup` | Create an account |
| `/login` | Log in |
| `/add-book` | Add a book |
| `/{id}` | View, update, or delete a book |
| `/{id}/update-book` | Edit a book |
