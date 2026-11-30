# react-native-blog

A simple blog app built with **React Native (Expo)** and **React Navigation**. Posts are stored in a mock REST API powered by **JSON Server**, and app state is managed with React Context + `useReducer`.

## Features

- List all blog posts
- View a single post
- Create a new post
- Edit an existing post
- Delete a post

## Tech Stack

- [Expo](https://expo.dev/) SDK 34 / React Native
- [React Navigation](https://reactnavigation.org/) v3 (stack navigator)
- [Axios](https://axios-http.com/) for HTTP requests
- [JSON Server](https://github.com/typicode/json-server) as a mock REST backend
- React Context API for state management

## Project Structure

```
.
├── App.js                      # Navigator setup and context provider
├── app.json                    # Expo configuration
└── src
    ├── api
    │   └── jsonServer.js       # Axios instance pointing to the JSON Server
    ├── components
    │   └── BlogPostForm.js     # Shared form for creating and editing posts
    ├── context
    │   ├── BlogContext.js      # Reducer and actions (get, add, edit, delete)
    │   └── createDataContext.js# Helper for building context + reducer pairs
    └── screens
        ├── IndexScreen.js      # List of posts
        ├── ShowScreen.js       # Post details
        ├── CreateScreen.js     # New post
        └── EditScreen.js       # Edit post
```

## Getting Started

### Prerequisites

- Node.js and npm
- Expo CLI (`npm install -g expo-cli`)
- Expo Go on your phone, or an iOS simulator / Android emulator

### 1. Install dependencies

```bash
npm install
```

### 2. Start the mock backend

Create a `db.json` file for JSON Server:

```json
{
  "blogposts": []
}
```

Then start the server (it runs on port 3000 by default):

```bash
npx json-server --watch db.json
```

To make the API reachable from a physical device, expose it with a tunnel such as [ngrok](https://ngrok.com/):

```bash
npx ngrok http 3000
```

### 3. Point the app to your API

Update `baseURL` in `src/api/jsonServer.js` with your JSON Server or ngrok URL:

```js
export default axios.create({
  baseURL: 'https://your-ngrok-url.ngrok.io'
});
```

### 4. Run the app

```bash
npm start        # Expo dev server
npm run android  # Android
npm run ios      # iOS
npm run web      # Web
```

## API Endpoints

| Method | Endpoint          | Description        |
| ------ | ----------------- | ------------------ |
| GET    | `/blogposts`      | Get all posts      |
| POST   | `/blogposts`      | Create a post      |
| PUT    | `/blogposts/:id`  | Update a post      |
| DELETE | `/blogposts/:id`  | Delete a post      |
