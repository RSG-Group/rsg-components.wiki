The Clock component brings the time to your [ReactJS](https://reactjs.org/) app using [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics). <br />
It's [supported](https://caniuse.com/#feat=svg) by all newer browsers.

By default, this component looks like this:

![Clock screenshot](https://i.imgur.com/wcY0l1K.png)

It can be achieved with the following code:
```
import React from 'react'
import { render } from 'react-dom'
import { Clock } from 'rsg-components'

render(<Clock />, document.getElementById("root"));
```

> The clock component is firstly available in version [`3.0.0-beta.1`](https://github.com/RSG-Group/rsg-components/tree/v3.0.0-beta.1) where `RSG` is [removed](https://github.com/RSG-Group/rsg-components/pull/14) from the components  and you have to import just `Clock` instead of `RSGClock`