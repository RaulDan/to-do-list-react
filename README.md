# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Module Federation mode

```sh
npm ci
npm run serve:federation
```

Start `npm run start:mock-server` separately for the API on 7000. Stop standalone
`npm start` first: both modes use port 3000. The entry is
`http://localhost:3000/remoteEntry.js`, container `todo_list`, exposing `./mount`
to Angular host 4201 and React host 3001.

`npm run build:federation` emits `build/federation`. Deploy the entry and all
chunks together with CORS allowing host origins. Standalone CRA builds clear
`build`, so run federation builds afterward if both artifacts are needed.
The dedicated Webpack build reuses `App` and its styles; standalone CRA scripts
remain unchanged.

Each mount creates its own React 19 root and Shadow DOM styles and returns an
idempotent disposer. Do not share its React runtime with the React 18 host.
Set `REACT_APP_TODO_API_URL` in the build process environment to change the API
URL (default `http://localhost:7000`). For PowerShell:
`$env:REACT_APP_TODO_API_URL = 'https://example.com'; npm run build:federation`.
The federation configuration reads process environment, not CRA's `.env` loader.

When a to-do is created, the app also creates a goal with the same name,
description and date, and 0% progress. It then notifies the host's event bus so
the mounted goals app refreshes. If goal creation fails, the saved to-do remains
and an error is shown; creating a goal is a separate API request. This also
creates goals in standalone mode, without a host event bus.

The goals API defaults to `http://localhost:7001`. Set
`REACT_APP_GOALS_API_URL` at build time to match the goals app's
`VITE_GOALS_API_URL`. Both the to-do and goals APIs must be running.

## Available Scripts

In the project directory, you can run:

### `npm run start:mock-server`

Runs the mock Node.js backend on [http://localhost:7000](http://localhost:7000).

The backend serves default to-do data from `static-mock-server/mock-data/todos.json` every time it starts and exposes these endpoints:

- `GET /todos` - get all to-dos
- `GET /todos/:id` - get a single to-do
- `POST /todos` - create a to-do
- `PUT /todos/:id` - update a to-do
- `DELETE /todos/:id` - delete a to-do

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
