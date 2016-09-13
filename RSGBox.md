__RSGBox__ is something like this ``` md ``` code box: <br> 
```
 something 
```

```
import React                from 'react';
import ReactDOM             from 'react-dom';
import { RSGBox }           from 'rsg-components';

export class MainComponent extends React.Component {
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

__You can set the width with "width" prop ... by default it's 95%__

### Props: ###

| Prop | Value Type | Value example |
|---|---|---|
| width | string | "100px" |
| color | string | "red" |
| opacity | string | "0.5" |

### Default styles: ###

| Style | Value |
|---|---|---|
| width | 95% |
| height | 20px |
| color | rgb(10, 10, 10) |
| background | rgb(230, 230, 230) |
| font-family | Verdana, Geneva, sans-serif |
| - | - |
| __text:__ | __text:__ |
| - | - |
| margin-left | 15px |
| background | rgb(230, 230, 230) |
| vertical-align | middle |

### WARNING: YOU CAN'T SET STYLE PROP ... <br> if you want to set more styles you must use CSS ###
***
#### RSGBox use rgb for colors ####
![RGB](https://github.com/Devs123/rsg-components/blob/master/images/W3S_rgb.png)