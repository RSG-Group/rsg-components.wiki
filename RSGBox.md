__RSGBox__ is something like this ``` md ``` code box: <br> 
```
 something 
```

```
import React                from 'react';
import ReactDOM             from 'react-dom';
import {RSGButton, RSGBox}  from 'rsg-components';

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