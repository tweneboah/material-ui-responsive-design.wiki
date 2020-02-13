Responsive design in material UI

1. Grid system
2. UseMediaQuery

## useMediaQuery

## STEPS

1. Import these
```js
import React, { useState, useEffect } from "react";
import { useMediaQuery} from "@material-ui/core";
import { makeStyles, useTheme } from "@material-ui/styles";
```
### useMediaQuery this helps us to get the breakpoint functions in material ui
### useTheme help us to get an instance of our default theme so that we can tab in all the features

* In our component create an instance of theme and matches
* Matches mean whenever a certain breakpoint matches the function from useMediaQuery will fire
```js
 const theme = useTheme();
  const matches = useMediaQuery(theme.breakpoints.down("md"));
```
* When you console.log(matches) it will return true or false and when you console.log(theme), you will get access to our default

