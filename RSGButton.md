**<RSGButton>BUTTON</RSGButton>** component by default (without props) look like this:

![Sorry, this isn't RSGButton ](https://github.com/Devs123/rsg-components/blob/master/images/default_button_example.png)

with just 
```
// You must: import React       from 'react'
// You must: import ReactDom    from 'react-dom'
// You must: import {RSGButton} from 'rsg-components'

var app = document.querySelector('#app');
ReactDOM.render(
  <RSGButton>BUTTON</RSGButton>, app
)

```

***
## Props: ##

| Props | Type | Description |
|---|---|---|
| standard props | standard | all standard React.js props for button: [http://goo.gl/SSrsHn](http://goo.gl/SSrsHn) |
| *background* | string like this: "red" | Set the background like the html style tag: **style="background: red"** |
| *color* | string like this: "blue" | Set the color like the html style tag: **style="color: blue"** |
| *fontSize* | string like this: "10px" | Set the fontSize like the html style tag: **style="font-size: 10px"** |
| *fontStyle* | string like this: "italic" | Set the fontStyle like the style tag: **style="font-style: italic"** |
| *opacity* | string like this: "0.5" | Set the opacity % like the html style tag: **style="opacity: 0.5"** |


**The special prop _"sizes"_ set the size of the button. It accept one of:**

| prop value | size styles |
|---|---|
| s | *padding: 1px 3px; font-size: 12px* |
| l | *padding: 5px 7px; font-size: 18px* |
| xl | *padding: 9px 11px; font-size: 20px* |
| xxl | *padding: 12px 14px; font-size: 25px* |
| default (without) | *padding: 5px 4px; font-size: 16px* |

### Examples: ###

* The props __"sizes"__ :
```
import React            from 'react';
import ReactDOM         from 'react-dom';
import { RSGButton }    from 'rsg-components';

class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <RSGButton sizes={`xxl`}>BUTTON</RSGButton>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);
```
__RESULT:__ <br>
![xxl button](https://github.com/Devs123/rsg-components/blob/master/images/xxl_button.png)

```
padding: 12px 14px; font-size: 25px
```

<blockquote class='anything-box'>
<p>The RSGButton support all standard React.js button's props</p>
</blockquote>

* background:
```
import React            from 'react';
import ReactDOM         from 'react-dom';
import { RSGButton }    from 'rsg-components';

export class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <RSGButton background={`red`}>BUTTON</RSGButton>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);
```

__RESULT:__<br>
![background example](https://github.com/Devs123/rsg-components/blob/master/images/background_red_example.png)