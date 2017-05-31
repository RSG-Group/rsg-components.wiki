__RSGBox__ is something like this ``` md ``` code box: <br> 
```
 something 
```

```
import React from 'react';
import ReactDOM from 'react-dom';
import { RSGBox } from 'rsg-components';

export default class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <RSGBox>npm install rsg-components</RSGBox>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);
```
__RESULT:__ <br>
![RSGBox](https://github.com/Devs123/rsg-components/blob/master/images/RSGBox.png)

### Props: ###

| Prop | Value Type | Value example |
|---|---|---|
| width | string | "100px" |
| color | string | "red" |
| opacity | string | "0.5" |
| height | string | "100em" |
| style | object | { width: "95px" } |

### Default styles (editable by passing them as values in an object passed to the styles prop (except width and color)): ###

| Style | Value |
|---|---|
| width | 95% |
| color | rgb(10, 10, 10) |
| background | rgb(230, 230, 230) |
| font-family | Verdana, Geneva, sans-serif |
| margin-left | 15px |
| background | rgb(230, 230, 230) |
| vertical-align | middle |

***
#### It is recommended to use rgb for colors. ####
![RGB](https://github.com/Devs123/rsg-components/blob/master/images/W3S_rgb.png)