# CCCTECHCENTER-REACT-BOOTSTRAP
An opinionated approach to a front-end for any ccctechcenter project.

To acquire the required resources:
`npm install`

To run:
`npm run build`

## Creating React-Redux Components
There are 2 main ways to create redux connected component:. One is to create a class that extends `React.Component`, and the other is to create a function that returns the jsx. The former is useful if you need to access local state or lifecycle methods.

### Example - React.Component
```jsx
import { React, PropTypes } from 'react'

class Foo extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
            ...
        }
    }
    
    render() {
        return (
            <div>...</div>
        )
    }
}

export default Foo
```

### Example - JSX Function
```jsx
import { PropTypes } from 'react'

const Foo = ({stateObject1 = [], stateObject2 = {}, actionsAwareFunction = f => f}) =>
  <div>...</div>

Foo.propTypes = {
  stateObject1: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.number.isRequired,
      name: PropTypes.string
    })
  ),
  stateObject2: PropTypes.shape({
  
  }),
  actionsAwareFunction: PropTypes.func
}

export default Foo
```


