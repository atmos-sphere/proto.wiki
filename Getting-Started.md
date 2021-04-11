## Prerequisites

- Node.js v15.x (<https://nodejs.org/en/>)
- `yarn` (`npm install --global yarn`)
- You can use any IDE or text editor
- (recommended) ESLint (<https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint>)

## Development Workflow

The dev workflow is really simple:

1. 

## Running Tests

The unit tests are located in `src/test`. You can run tests like so:

```bash
yarn test
```

## Production Build

You can optionally build the app for production, but this is not needed as the app is deployed automatically to Elastic Beanstalk:

```bash
# Make a production build
yarn build

# Serve the app
yarn start
```