# Chatbot React App

A simple React chatbot project with local `Register` / `Login` authentication and a user-facing frontend.

## Project Overview

- Built with Create React App and React 19.
- Includes authentication UI in `src/auth/Login.jsx` and `src/auth/Register.jsx`.
- User accounts are stored locally in browser `localStorage`.
- Main app pages are rendered from `src/App.js`, with component files under `src/`.

## Features

- Register a new account with email and password
- Login using the registered credentials
- Local authentication without a backend server
- React frontend running in the browser

## Requirements

- Node.js installed
- npm available

## Run the project

1. Open a terminal in the project root:
   `c:\Users\Kiruthika\OneDrive - esoft.lk\Documents\chatbot\chatbot\chatbot`
2. Install dependencies:
   `npm install`
3. Start the development server:
   `npm start`
4. Open the app in your browser:
   `http://localhost:3000`

## Authentication flow

- There are no default credentials baked into the app.
- First, click `Register` and create an account.
- Then use the same email and password to log in.
- Registered users are saved in browser `localStorage` under the `users` key.

## Available scripts

### `npm start`

Starts the app in development mode.

### `npm test`

Runs the test suite.

### `npm run build`

Builds a production-ready version into the `build` folder.

### `npm run eject`

Ejects the app configuration if you want complete control over the build setup.

## Source structure

- `src/App.js` — main application component
- `src/index.js` / `src/main.jsx` — app entry points
- `src/auth/Login.jsx` — login form and validation
- `src/auth/Register.jsx` — registration form and account storage
- `src/data/Greetings.js` — greeting data
- `src/data/Questions.js` — question data

## Notes

- Use Chrome, Edge, or Firefox for development.
- Clear browser storage if you want to reset registered users.
