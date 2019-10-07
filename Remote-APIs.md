##Read

  * [async actions](https://redux.js.org/advanced/async-actions)
    * An action informing the reducers that the request began.
    * An action informing the reducers that the request finished successfully.
    * An action informing the reducers that the request failed.
  * [redux thunk](https://alligator.io/redux/redux-thunk/)
    * The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.
```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { createStore, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import thunk from 'redux-thunk';

import rootReducer from './reducers';
import App from './App';

// use applyMiddleware to add the thunk middleware to the store
const store = createStore(rootReducer, applyMiddleware(thunk));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

  * [suspense (alpha/beta)](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/)

## Watch
  * [dan abramov on suspense](https://www.youtube.com/watch?v=6g3g0Q_XVb4)

## Bookmark
  * [thunk middleware](https://github.com/reduxjs/redux-thunk)
