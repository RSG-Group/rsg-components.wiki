You must import ``` RSGFormBasic ``` from _rsg-components_ <br>
```
import { RSGFormBasic }   from 'rsg-components';
```
***
Default look of RSGFormBasic:

> This example is an image:

![https://github.com/Devs123/rsg-components/blob/master/images/RSGFormDefault.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGFormDefault.png)

_With just: `<RSGFormBasic></RSGFormBasic>`. Example:_

```
import React                  from 'react';
import ReactDOM               from 'react-dom';
import { RSGFormBasic }       from 'rsg-components';

export class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <RSGFormBasic></RSGFormBasic>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);
```
***
**Props: _all (standard react) form props (and styles)_**
***
_action_ **prop example:** <br>
```
<RSGFormBasic action={'test'}></RSGFormBasic>
```
After fill the inputs and click "SUBMIT" you will be requested: <br>
![https://github.com/Devs123/rsg-components/blob/master/images/FormURL.png](https://github.com/Devs123/rsg-components/blob/master/images/FormURL.png) <br>
> We fill the inputs: user with "user" and password with "password"