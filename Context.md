Context is dope, its like state in that it still uses classes but its better in most other ways since it doesn't need to be explicitly passed. 

All the options
https://github.com/diegohaz/awesome-react-context

## the pattern I will be focusing on

```javascript
import React from 'react';

export const SettingsContext = React.createContext();


class SettingsProvider extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      title: 'Daily Dose of Code'
    };
  }
  changeTitleTo = title => this.setState({ title });

  render() {
    return (
      <SettingsContext.Provider value={this.state}>
        {this.props.children}
      </SettingsContext.Provider>
    );
  }
}

export default SettingsProvider;

```

## then its used with this pattern 

```javascript
import React, { useContext } from 'react';
import { SettingsContext } from '../settings/site-context.js';

const Content = (props) => {

  const context = useContext(SettingsContext);

  const handleSubmit = e => {
    e.preventDefault();
  };

  return (
    <div>
    <h1>{context.title}</h1>
    <form onSubmit={handleSubmit}>
      <h2>Site Settings</h2>
        <span>Site Title</span>
        <input
          placeholder="Site Title"
          name="title"
          onChange={e => context.changeTitleTo(e.target.value)}
          />
          </form>
          </div>
    );
};

export default Content;
```

Here is the middle man for this
```javascript
import React from 'react';
import EditorWithFunctionalContext from './functional-context.js';
class Content extends React.Component {

  render() {
    return (
      <>
        <h2>Functional Context</h2>
        <EditorWithFunctionalContext />
      </>
    );
  }
}

export default Content;
```
and here is the last connector 
```javascript
import React from 'react';

import SettingsContext from './components/settings/site-context.js';
import Main from './main.js';

export default class App extends React.Component {
  render() {
    return (
      <SettingsContext>
        <Main />
      </SettingsContext>
    );
  }
}
```

```javascript

```