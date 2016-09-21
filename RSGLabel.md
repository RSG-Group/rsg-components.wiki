![RSGLabel](https://raw.githubusercontent.com/Devs123/rsg-components/master/images/RSGLabel.png)
#### image URL [https://raw.githubusercontent.com/Devs123/rsg-components/master/images/RSGLabel.png](https://raw.githubusercontent.com/Devs123/rsg-components/master/images/RSGLabel.png) ####

***
You must ``` import ``` ``` RSGLabel ``` from __rsg-components__ 
```
import { RSGLabel }   from 'rsg-components';
```

The code of the example in [image](https://raw.githubusercontent.com/Devs123/rsg-components/master/images/RSGLabel.png):
```
import React                  from 'react';
import ReactDOM               from 'react-dom';
import { RSGLabel }           from 'rsg-components';

export class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <h1>RSGLabel: default without props | h1 <RSGLabel>default</RSGLabel></h1>
        <p>RSGLabel: default without props | p <RSGLabel>default</RSGLabel></p>
        <div>RSGLabel: default without props | div <RSGLabel>default</RSGLabel></div>
        <h1>RSGLabel: default | prop labelType: "de" | prop color: "white" | h1 | <RSGLabel labelType={`de`} color={`white`} >default</RSGLabel></h1>
        <h2>RSGLabel: success | prop labelType: "s" | h2 <RSGLabel labelType={`s`} >success</RSGLabel></h2>
        <h3>RSGLabel: warning | prop labelType: "w" | h3 <RSGLabel labelType={`w`} >warning</RSGLabel></h3>
        <h3>RSGLabel: danger | prop labelType: "d" | h3 <RSGLabel labelType={`d`} >danger</RSGLabel></h3>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);
```

## Props: ##

| prop name | type | small example |
|---|---|---|
| standard props | - | props like this: **style**, **onClick** and other: [http://goo.gl/SSrsHn](http://goo.gl/SSrsHn) |
| color | string | color={"red"} |
| opacity | string | opacity={"0.5"} |
| labelType | string | labelType={"de"} |
``` // You can use style tag to add other styles ```

**labelTypes**

| labelType value | background | type |
|---|---|---|
| without _labelType_ or **de** | rgb(195, 195, 195) | default |
| s | rgb(85, 180, 90) | success |
| w | rgb(255, 150, 25) | warning |
| d | rgb(220, 75, 75) | danger |

## Styles of RSGLabel: ##
| style name | value | note |
|---|---|---|
| color | rgb(10, 10, 10) | - |
| font-family | monospace | - |
| font-size | .975em | [https://goo.gl/DqO6Rd](https://goo.gl/DqO6Rd) |
| padding | 175em .3em | [https://goo.gl/DqO6Rd](https://goo.gl/DqO6Rd) |
| border-radius | .235em | [https://goo.gl/DqO6Rd](https://goo.gl/DqO6Rd) |

# Examples: #
* **labelTypes:**

![https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_default.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_default.png)

```
<RSGLabel labelType={`de`} >default</RSGLabel> <RSGLabel>default</RSGLabel>
```
***
![https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_success.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_success.png)

```
<RSGLabel labelType={`s`} >success</RSGLabel>
```
***
![https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_warning.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_warning.png)

```
<RSGLabel labelType={`w`} >warning</RSGLabel>
```
***
![https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_danger.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_danger.png)

```
<RSGLabel labelType={`d`} color={`white`}>danger</RSGLabel>
```
***
* **The prop opacity:**

![https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_opacity.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_opacity.png)

```
<RSGLabel opacity={`0.5`} labelType={`s`} >success</RSGLabel>
```
***
* **The prop color:**

![https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_danger.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGLabel_danger.png)

```
<RSGLabel labelType={`d`} color={`white`}>danger</RSGLabel>
```