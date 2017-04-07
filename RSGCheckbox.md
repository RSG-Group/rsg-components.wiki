## ```RSGCheckbox```
```RSGCheckbox``` is Component from ```rsg-components``` released in ```v2.0.13```
<br> ![RSGCheckbox](https://raw.githubusercontent.com/Devs123/rsg-components/master/images/Checkboxes.png) <br>
View RSGCheckbox without ```rsg-components```: http://codepen.io/radicho/pen/jBJjPb <br>
More info: https://goo.gl/RjIDf0
## Usage
You must import the component in your javascript file...
```
import { RSGCheckbox } from 'rsg-components';
```
And you must import css file in your HTML...
```
<link rel="stylesheet" type="text/css" href="path_to_file">
```
The default path is ```node_modules/rsg-components/src/checkbox/checkbox.min.css``` but you can download file in another folder (_path_)... <br> Gist here: https://goo.gl/t7m9SM

_Syntax:_
```
<RSGCheckbox />
```
## Whats inside ```RSGCheckbox```?
### HTML
This is ```HTML``` code inside ```RSGCheckbox```:
```
<link rel="stylesheet" type="text/css" href="path_to_file">
<label class="switch">
  <input type="checkbox" />
  <span></span>
</label>
```
Here the _class switch_ is **very importnant!!!**<br>
### CSS
CSS here: https://goo.gl/t7m9SM

View ```RSGCheckbox.js``` file (with React.js) **here:** https://github.com/Devs123/rsg-components/blob/master/lib/RSGCheckbox.js<br>

***

_... And now **YOU CAN USE** something like ```RSGCheckbox``` **DIRECT IN YOUR HTML** document!... **HOW?!?**_
<br> Your HTML: <br>
```
...
<link rel="stylesheet" type="text/css" href="path_to_file">
<label class="switch">
  <input type="checkbox" />
  <span></span>
</label>
...
```
Now replace ```path_to_file``` with path to downloaded css file: https://goo.gl/t7m9SM

**You are ready!**
