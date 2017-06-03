```RSGCheckbox``` is a Component released in version ```2.0.13```
<br> _Preview:_
<br> ![RSGCheckbox](https://raw.githubusercontent.com/Devs123/rsg-components/master/images/Checkboxes.png) <br>

## Usage
You have to use the following code:
```
import React            from 'react';
import ReactDOM         from 'react-dom';
import { RSGCheckbox }  from 'rsg-components';

class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <RSGCheckbox/>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);

```
 > Input (RSGCheckbox) is a void element tag and must neither have children!

# Props
 > The RSGCheckbox supports all standard props React inputs accept.

More info [here](http://goo.gl/SSrsHn).

***

We worked hard to build styles of ```RSGCheckbox```.
Every developer can read small tutorial and learn how to build his own checkbox styles - [more information here](https://medium.com/@radicho/customized-checkboxes-9190f969b681).

View [codepen](http://codepen.io) source [here](https://codepen.io/radicho/pen/jBJjPb).