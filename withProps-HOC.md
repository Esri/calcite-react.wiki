## Problem
Typical CSS UI libraries use classes on top level components in order to display with a desired style variant, Calcite-React's components rely on javascript properties to configure these UI changes. Because a prop may be needed on several child components for everything to display correctly we need to pass these props automatically so the user doesn't have to manually add `wide` to every sub component of a `Card`.

## Solution
By using a Higher Order Component (HOC) we can standardize the structure of our components and the props to be passed to each sub component. `withProps` is a HOC that takes a single argument (an object with our config of sub components and the props to be passed) and returns a function that in turn takes our Component as an argument and returns a Component with our desired functionality.

## Implementation
```
import PropTypes from 'prop-types';
import React from 'react';

// Import our HOC to pass props through to child components
import withProps from '../utils/withProps';

import { StyledCard } from './Card-styled';

// Define our object used to inform the HOC which props to pass to its children components
// Key corresponds to the child component `type.name`
// Value is an array of props, as strings, to be passed to the child component
const childProps = {
  CardImage: ['shaped', 'wide'],
  CardContent: ['shaped', 'wide']
};

const Card = ({ children, bar, shaped, wide, ...other }) => {
  return (
    <StyledCard bar={bar} shaped={shaped} wide={wide} {...other}>
      {children}
    </StyledCard>
  );
};

Card.propTypes = {
  /** Description TBD */
  children: PropTypes.node,
  /** Description TBD */
  bar: PropTypes.string,
  /** Description TBD */
  shaped: PropTypes.bool,
  /** Description TBD */
  wide: PropTypes.bool
};

Card.defaultProps = {};

// Invoke the HOC passing our childProps object defined above
export default withProps(childProps)(Card);
```