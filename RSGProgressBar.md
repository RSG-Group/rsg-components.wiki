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

> RSGProgressBar always MUST have got id