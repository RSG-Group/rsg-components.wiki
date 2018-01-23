The `ProgressBar` component displays the loading processes in your ReactJS app. 
It's supported by all newer browsers.

The component by default looks like this: <br/>
![RSGProgressBar](https://raw.githubusercontent.com/Devs123/rsg-components/b13212b3587a24ecfd6ed4e089b43bc0a985bee1/images/RSGPB_checkeredFalse.png)

You can also customize it to look even better:
<br>
![RSGProgressBar checkered](https://raw.githubusercontent.com/Devs123/rsg-components/dfb952dd7f83305727207ed2335d9c27e8e3e64f/images/intro_tips.png)

It can be achieved with the following code:

```
import React from 'react'
import { render } from 'react-dom'
import { RSGProgressBar } from 'rsg-components'

render(
  <RSGProgressBar id='string' progressCount={number}>
    Children
  </RSGProgressBar>,
  document.getElementById("root")
);
```

> In version `3.0.0-beta.1` and later `RSG` is [removed](https://github.com/RSG-Group/rsg-components/pull/14) from the components so you have to use only `ProgressBar` instead of `RSGProgressBar`

`RSGProgrssBar` uses styles for the `anim-mode` from external [`less`](http://lesscss.org/) files, that's why "`id`" is required. In that mode the component must have not children, instead you can set display text in the [`anim`](https://github.com/RSG-Group/rsg-components/blob/master/less/progress_anim.js)-mode function.


### "anim-mode"

To make `RSGProgressBar` animation you have to use external "`anim`" function. It can be loaded in the `body` section of your web app.
```
<script src='node_modules/rsg-components/less/progress_anim.js'></script>
<script type="text/javascript">
  // example for simple RSGProgressBar animation
  anim("Please wait ...", "ready", 100, 500, "#ProgressBarId");
</script>
```

*Syntax:*
```
anim(txt1, txt2, progressCount, speed, selector)
```

 * __txt1__ is the text before the progress status (count);
 * __txt2__ is the text after the progress status (count);
 * __progressCount__ is the progress status (count);
 * __speed__ is the speed (in milliseconds) of 1 percent of the process loading time

 * __selector:__ the id of your `ProgressBar` component (including the "#" symbol) - *"#your_ProgressBar_id"*

## Custom props

| Prop | Type | Description |
|---|---|---|
| progressCount | number | How many percent of the displayed process already completed |
| anim | boolean | Is the progress bar animated |
| checkered | string/boolean | Is the bar checkered or animated |

## What's next?
Check out this basic HTML/CSS alternative of `RSGProgressBar` - https://jsfiddle.net/8ajbyLtk/1/ to understand better how [this component](https://github.com/RSG-Group/rsg-components/blob/master/src/ProgressBar.js) works.

 > The `RSGProgressBar` will be renewed soon, so it'll be easier to make animations. You can help by contributing or joining us in Slack: http://rsg-slack.herokuapp.com/
