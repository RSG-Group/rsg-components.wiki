``` RSGProgressBar ``` is new component. <br>
![RSGProgressBar](https://raw.githubusercontent.com/Devs123/rsg-components/dfb952dd7f83305727207ed2335d9c27e8e3e64f/images/intro_tips.png) <br>
![RSGProgressBar checkered: alse](https://raw.githubusercontent.com/Devs123/rsg-components/b13212b3587a24ecfd6ed4e089b43bc0a985bee1/images/RSGPB_checkeredFalse.png)<br>
Animated ProgressBars similar the real: <br>
"anim" mode; ``` checkered={true} ``` - https://jsfiddle.net/8ajbyLtk/show/ <br>
"anim" mode; ``` checkered={"animated"} ``` - https://jsfiddle.net/xswaw76c/show/

You __must__ import ``` rsg-components ```
```
import { RSGProgressBar }   from 'rsg-components';
```
### USE: ###
```
<RSGProgressBar your props; id={string} progressCount={number} other custom props>Children</RSGProgressBar>
```
__Custom props__ 

| Prop | Value Type | Value example |
|---|---|---|
| progressCount | number | 50 |
| anim | boolean | true/false |
| checkered | string/boolean | true/false/"animated" |

> RSGProgressBar always MUST have got id <br>
> RSGProgressBar always MUST have got progressCount unless you are in "anim"-mode <br>
> If you are in "anim"-mode you MUST NOT set children in *JS* file (with React)

***
### "anim"-mode example: ###
For animation like this https://jsfiddle.net/8ajbyLtk/show/ use ``` anim() ``` function <br>
Paste this code at the bottom of your html

*YOUR HTML:*
```
<!DOCTYPE html>
<html>
<head>
  <title>your_title</title>
  <!-- Other tags -->
</head>
<body>
  <div id="app"></div>
  <!-- Other tags -->
  <script type="text/javascript" src="js/scripts.min.js"></script>
  <!-- paste your js file path instead js/scripts.min.js -->

  <!-- The bottom of the page - progress_anim.js -->
  <script src='node_modules/rsg-components/src/progress_anim.js'></script>
  <script type="text/javascript">
    anim("Please wait ...", "ready", 100, 500, "#ProgressBar2");
  </script>
</html>
```
*YOUR JS:*
```
import React                          from 'react';
import ReactDOM                       from 'react-dom';
import { RSGProgressBar }             from 'rsg-components';

export class MainComponent extends React.Component {
  render(){
    return(
      <div>
        <RSGProgressBar id={`ProgressBar2`} anim={true}></RSGProgressBar>
      </div>
    )
  }
}

var app = document.getElementById('app');
ReactDOM.render(<MainComponent />, app);
```
*Result:* (like this) https://jsfiddle.net/8ajbyLtk/1/show/ <br>
> In the link there is demo with __NO__ *EcmaScript2015* just plain __JS__ and __CSS__

*Syntax:*
```
anim(txt1, txt2, progressCount, speed, selector)
```
 * __txt1__ is the text before the rate
 * __txt2__ is the text behind the rate
 * __progressCount__ is the last rate/count
 * __speed__ is speed between two rates
 * __selector:__ *"#yourRSGProgressBar_id"*