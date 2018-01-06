The Clock component brings the time to your [ReactJS](https://reactjs.org/) app using [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics). <br />
It's [supported](https://caniuse.com/#feat=svg) by all newer browsers.

By default, this component looks like this:

![Sorry, this screenshot can't be displayed right now.](https://i.imgur.com/wcY0l1K.png)

It can be achieved with the following code:
```
import React from 'react'
import { render } from 'react-dom'
import { Clock } from 'rsg-components'

render(<Clock />, document.getElementById("root"));
```

> The clock component is firstly available in version [`3.0.0-beta.1`](https://github.com/RSG-Group/rsg-components/tree/v3.0.0-beta.1) where `RSG` is [removed](https://github.com/RSG-Group/rsg-components/pull/14) from the components  and you have to import just `Clock` instead of `RSGClock`

[Check out this live demo](https://codesandbox.io/s/jvn76m3pp9)

## Props:
| Prop | Type | Default value | Description |
|---|---|---|---|
| standard props | not specified |  | all standard React props for a *div or span: [http://goo.gl/SSrsHn](http://goo.gl/SSrsHn) |
| *size* | number (_positive number bigger than 20_) | 200 | Change the SVG sizes and proportions |

> *The main SVG is placed in a div but if you set too small size, the clock won't be displayed as SVG, that's why standard props are for div **_OR_** span: