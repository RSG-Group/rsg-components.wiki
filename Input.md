The Input component is styled
This component, by default, looks like these variants: <br />

| Default | Selected | Filled with text & on focus |
|---|---|---|
| ![Input](https://imgur.com/xp6KjJl.png) | ![Selected Input](https://imgur.com/rE10xNb.png) | ![Selected Input filled with text ](https://imgur.com/kJEtTA2.png) |

It can be achieved with the following code:
```
import React from 'react'
import ReactDOM from 'react-dom'
import {RSGButton} from 'rsg-components'

var app = document.querySelector('#app');
ReactDOM.render(
  <Input>BUTTON</Input>, app
)
```

> The Input component will be firstly available after version [`3.0.0-beta.1`](https://github.com/RSG-Group/rsg-components/tree/v3.0.0-beta.1) where `RSG` is [removed](https://github.com/RSG-Group/rsg-components/pull/14) from the components and you have to import just `Clock` instead of `RSGClock`!

## Props

The `Input` component allows all React props related to input, so it's fully customizable.