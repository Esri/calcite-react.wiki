## Problem
Difficult to pass props from a parent component to all its child components that need it

## Solution
A Higher Order Component (HOC) can standardize this practice with minimal configuration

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