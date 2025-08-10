# S2S Redux Convention Plugins

A collection of Babel plugins for [s2s](https://github.com/akameco/s2s) that automates React Redux development by following convention over configuration principles.

## About

This monorepo contains plugins that dramatically reduce boilerplate code when developing React Redux applications. Instead of manually writing actions, reducers, sagas, and API calls, these plugins generate code based on simple naming conventions.

**Sample Project**: [s2s-redux-actions-sample](https://github.com/cndlhvn/s2s-redux-actions-sample)

## Philosophy

React Redux development traditionally involves a lot of repetitive coding:
- Creating action creators
- Writing reducers with identical patterns
- Setting up sagas for async operations
- Defining API endpoints

This plugin collection embraces **Convention over Configuration (CoC)** and **Don't Repeat Yourself (DRY)** principles to eliminate this boilerplate.

## Available Plugins

### Core Plugins

#### Action Management
- **babel-plugin-s2s-action-builders** - Generate action name declarations
- **babel-plugin-s2s-redux-actions** - Generate redux actions from simple names
- **babel-plugin-s2s-redux-actions-root** - Auto-manage action exports

#### Reducer Management  
- **plugin-s2s-redux-actions-reducers** - Generate redux action reducers
- **babel-plugin-s2s-redux-actions-reducers-manager** - Manage reducer creation
- **babel-plugin-s2s-redux-actions-reducers-root** - Auto-manage reducer exports

#### Saga Management
- **babel-plugin-s2s-redux-sagas** - Generate redux sagas
- **babel-plugin-s2s-redux-sagas-manager** - Manage saga creation  
- **babel-plugin-s2s-redux-sagas-root** - Auto-manage saga exports

#### API Management
- **babel-plugin-s2s-axios-api** - Generate axios API calls
- **babel-plugin-s2s-axios-api-manager** - Manage API endpoint creation
- **babel-plugin-s2s-axios-api-root** - Auto-manage API exports

### Manager Plugins

Manager plugins provide the most powerful workflow by coordinating multiple plugins:

- **babel-plugin-s2s-redux-actions-manager** - Coordinate actions, reducers, sagas, and APIs
- **babel-plugin-s2s-redux-actions-reducers-manager** - Manage actions and reducers together
- **babel-plugin-s2s-redux-sagas-manager** - Manage sagas with actions  
- **babel-plugin-s2s-axios-api-manager** - Manage API endpoints with actions

### Utility Plugins
- **s2s-handler-babel-object-rest-spread** - Handle object rest/spread syntax

## How It Works

### Individual Plugin Workflow

1. **Write action names** in `src/actions/*.js` files:
   ```js
   getPokemonRequest
   ```

2. **Plugins automatically generate**:
   ```js
   export const getPokemonRequest = createAction("GET_POKEMON_REQUEST");
   export const getPokemonSuccess = createAction("GET_POKEMON_SUCCESS"); 
   export const getPokemonFailure = createAction("GET_POKEMON_FAILURE");
   ```

### Manager Plugin Workflow (Recommended)

1. **Create a builder file** `src/builders/pokemon.js`:
   ```js
   getPokemonRequest
   ```

2. **Manager plugins automatically create and sync**:
   - `src/actions/pokemon.js` - Action creators
   - `src/reducers/pokemon.js` - Reducers with proper action handling
   - `src/sagas/pokemon.js` - Sagas with async logic
   - `src/api/pokemon.js` - API endpoint definitions

3. **All files stay synchronized** - change the builder and all related files update

## Key Features

- **Convention-based**: Follow simple naming patterns, get complete Redux setup
- **Request/Success/Failure pattern**: Automatic async action triplets
- **File synchronization**: Manager plugins keep related files in sync
- **Template system**: Customizable code templates
- **Safety**: Files are created but never automatically deleted

## Getting Started

See the [sample repository](https://github.com/cndlhvn/s2s-redux-actions-sample) for a complete tutorial that walks through:

- Setting up s2s configuration
- Creating Redux actions, reducers, sagas, and APIs
- Building a cryptocurrency information app
- Using both individual plugins and manager plugins

## Installation

Each plugin can be installed individually:

```bash
yarn add --dev babel-plugin-s2s-redux-actions
yarn add --dev babel-plugin-s2s-redux-actions-manager
# ... etc
```

## Documentation

Each plugin directory contains detailed README with:
- Installation instructions
- Configuration examples  
- Usage patterns
- Test examples

## Benefits

- **90% less boilerplate** - Write action names, get complete Redux setup
- **Faster development** - Focus on business logic, not Redux ceremonies  
- **Consistent patterns** - All team members follow same conventions
- **Easy refactoring** - Change action names and everything updates
- **Reduced errors** - No more mismatched action types across files

## License

MIT