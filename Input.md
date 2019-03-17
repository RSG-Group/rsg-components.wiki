The component, by default, looks like these variants: <br />

| Default | Focused | Filled with text; on focus |
|---|---|---|
| ![Input](https://imgur.com/xp6KjJl.png) | ![Selected Input](https://imgur.com/rE10xNb.png) | ![Selected Input filled with text ](https://imgur.com/kJEtTA2.png) |

It can be achieved with the following code:
```
import { Input } from 'rsg-components'
const app = document.querySelector('#app');
ReactDOM.render(
  <Input>BUTTON</Input>, app
)
```

The Input component is available after version [`3.0.0-beta.1`](https://github.com/RSG-Group/rsg-components/tree/v3.0.0-beta.1)

## Props

This component allows all React props related to input, so it's fully customizable.