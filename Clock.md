The Clock component brings the time to your [ReactJS](https://reactjs.org/) app using [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics). <br />
It's [supported](https://caniuse.com/#feat=svg) by all newer browsers.

By default, this component looks like this:

![Sorry, this screenshot can't be displayed right now.](https://i.imgur.com/Rhfb2Vc.gif)

It can be achieved with the following code:
```
import React from 'react'
import { render } from 'react-dom'
import { Clock } from 'rsg-components'

render(<Clock />, document.getElementById("root"));
```

> The clock component is firstly available in version [`3.0.0-beta.1`](https://github.com/RSG-Group/rsg-components/tree/v3.0.0-beta.1) where `RSG` is [removed](https://github.com/RSG-Group/rsg-components/pull/14) from the components  and you have to import just `Clock` instead of `RSGClock`

[Check out this live demo](https://codesandbox.io/s/jvn76m3pp9)

## Props
| Prop | Type | Default value | Description |
|---|---|---|---|
| standard props | not specified |  | all standard React props for a *div or span: [http://goo.gl/SSrsHn](http://goo.gl/SSrsHn) |
| *size* | number (_positive number bigger than 20_) | 200 | Change the SVG sizes and proportions |
| *seconds* | boolean | false | **If the size prop IS SMALLER than 95** use this to specify whether to show seconds. |

> *The main SVG is placed in a div but if you set too small size, the clock won't be displayed as SVG, that's why standard props are for div **_OR_** span.

### The prop `size`:
If the prop's value is between 20 and 95 the clock is show as text with font size: [`size / 2.5`](https://github.com/RSG-Group/rsg-components/blob/master/src/Clock.js#L71); <br />
If the value of `size` is bigger than 95 it's shown as SVG. [View how the sizes are calculated](https://github.com/RSG-Group/rsg-components/blob/master/src/Clock.js#L84);

## Examples

| Code | Screenshot | Notes |
|---|---|---|
| `<Clock />` | ![Sorry, this screenshot can't be displayed right now.](https://i.imgur.com/wcY0l1K.png) | The default component Clock |
| `<Clock size={50} />` | ![Sorry, this screenshot can't be displayed right now.](https://imgur.com/GjRYfVG.png) |  |
| `<Clock size={75} seconds={true} />` | ![Sorry, this screenshot can't be displayed right now.](https://i.imgur.com/HQbcYd9.gif) | `seconds` enabled |
| `<Clock size={100} />` | ![Sorry, this screenshot can't be displayed right now.](https://i.imgur.com/4cSWExW.png) | Resizable clock to fit anywhere |