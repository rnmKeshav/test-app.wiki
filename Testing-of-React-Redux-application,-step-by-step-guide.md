# Introduction

- This application is using `react`, `redux`. To test this application we will use `jest`, `enzyme`
- `React`, `Redux` application has simple flow.
- `=> containers => components => actions => reducers => containers =>`

# Setting up `jest`

Install `jest` as dev dependencies

- `npm install jest --save-dev`

Jest needs some configuration setup before we run any test. This configuration can be done inside `package.json` file or in a separate file named `jest.config.js`

## Configuration

- Make a separate file named `jest.config.js` to hold all jest related configuration

```
module.exports = {
  verbose: true,
  bail: true, // To stop Jest running tests after the first failure
  testPathIgnorePatterns: ["<rootDir>/build/", "<rootDir>/node_modules/"], // <rootDir> gets replaced with the path to the folder that contains config file.
};
```

`testPathIgnorePatterns` is used to tell `jest` about directories, files you don't want it to find test files. Possibly because your test files are not present or you want to exclude those directories from testing.

- Add command to run test into your `package.json` file.

```
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch"
  }
```

Now we can run test once with `npm run test`.

We can run test in `watch` mode with `npm run test:watch`

Thats it. Basic configuration is done.

# Writting test

- Lets create `__test__` folder inside root directory which will hold all of our test files.
- Inside `__test__` folder, create another folder named `hooks` which will hold any of required helper function, api responses or any kind of data required during testing.
- Out of `containers`, `components`, `actions` and `reducers`, `reducers` are easiest to test. Lets start with reducers.

## Testing `Reducers`

We will use two methods to test reducers

1.  Assertion method. Using `expect`
2.  With `snapshot` testing

## Method 1: Assertion method. Using `expect`

We will test this file

> `#src/reducers/loggedin_user.js`

```
import { actionTypes } from "../helpers/constants";

const initialState = {
  isFetching: false,
  isModalOpen: false,
  error: {
    status: false,
    body: {}
  },
  userHandle: "",
  details: {}
};

const updateUserData = (state = initialState, action) => {
  switch (action.type) {
    case actionTypes["LOGGEDIN_USER/CHANGE_HANDLE"]:
      return Object.assign({}, state, { userHandle: action.payload.handle });

    case actionTypes["LOGGEDIN_USER/DATA_FETCH_STARTED"]:
      return Object.assign({}, state, { isFetching: true, isModalOpen: false });

    case actionTypes["LOGGEDIN_USER/DATA_FETCH_FAILURE"]:
      return Object.assign({}, state, {
        isFetching: false,
        error: { state: true, body: action.payload }
      });

    case actionTypes["LOGGEDIN_USER/DATA_FETCH_SUCCESS"]:
      return Object.assign({}, state, {
        isFetching: false,
        error: initialState.error,
        details: action.payload.data,
        isModalOpen: true
      });

    case actionTypes["LOGGEDIN_USER/UPDATE_TO_LOCALSTORE"]:
      window.localStorage.loggedinUser = JSON.stringify(state.details);
      return Object.assign({}, state, { isModalOpen: false });

    case actionTypes["LOGGEDIN_USER/UPDATE_DETAIL_FROM_LOCALSTORAGE"]:
      let details = JSON.parse(window.localStorage.getItem("loggedinUser")) || {};

      return Object.assign({}, state, { details });

    case actionTypes["LOGGEDIN_USER/CLOSE_CONFIRMATION_MODAL"]:
      return Object.assign({}, state, { isModalOpen: false });

    default:
      return state;
  }
};

export default updateUserData;
```

1.  Create another folder `reducers` inside `__test__` folder
2.  Create a file named after your `reducer` file in your code, with extension as `test.js`. Ex: `reducerFile.js` => `reducerFile.test.js` inside `reducers` of `__test__` folder.
3.  Create a file named `initial_states.js` inside `hooks` directory that we already have created. This file will hold our entire project's initial states defined inside reducers.
4.  Start testing first reducer file named `loggedin_user.js`

> `#__test__/hooks/initial_state.js`

```
let loggedinUser = {
  isFetching: false,
  isModalOpen: false,
  error: {
    status: false,
    body: {}
  },
  userHandle: "",
  details: {}
};

module.exports = {
  loggedinUser
};
```

> `#__test__/reducers/loggedin_user.test.js`

```
import loggedinUser from "../../src/reducers/loggedin_user";
import { loggedinUser as loggedinUserInitialState } from "../hooks/initial_states";
```

#### Scenario 1: when invalid action is dispatched, initial state should be returned

> `#src/actions/some_action_file.js`

```
  dispatch({
    type: "SOME_UNDEFINED_ACTION"
  })
```

> `#__test__/reducers/loggedin_user.test.js`

```
  test("Should return initial state for not defined action type", () => {
    expect(
      loggedinUser(undefined, {
        type: actionTypes["SOME_UNDEFINED_ACTION"]
      })
    ).toEqual(loggedinUserInitialState);
  });
```

Reducers are nothing but a function which gets called everytime we `dispatch` an action. While calling reducer function`redux` passes our state as first parameter and `dispatched action` as second.

So, when we call our reducer function manually, we will have to pass state as first and action as second parameter.

In this scenario, when we call reducer manually, it would return initial state as action type is invalid. By invalid we mean, none of action type matches in this reducer. So, we are `expecting` return of called reducer to be `loggedinUserInitialState`.
