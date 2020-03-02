# Context API

## Context
- Context provides a means of passing state down the component tree through a Provider/Consumer relationship.

- At as high a level as makes sense, a “provider” can make it’s state available, along with means of altering it (methods).

```
import React from 'react';

export const SettingsContext = React.createContext();

class SettingsProvider extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      changeTitleTo: this.changeTitleTo,
      title: 'My Amazing Website',
    };
  }

  changeTitleTo = title => {
    this.setState({ title });
  };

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
- At the lower levels any component can “opt-in” and become a “consumer” and receive `this.state` from context.

- In a class style component, you can attach to context in 2 ways:
- Wrap your component with, and use a function to “get” the context object itself, which is this.state from the provider component.

- Statically declare a connection to the context provider and then use `this.context` to connect to state from the context provider.

- In a functional component, you can use the `useContext()` hook to tap right in.

Returns and provides access to whatever your context provider exports

- In this example, our context provider gives us a `title` property and a `changeTitleTo()` method that we can call. This is much easier than referencing the context variable inline as you normally would.

- Note – the context API is still critically important even with this hook available. Not every React shop is using hooks, so know both ways.