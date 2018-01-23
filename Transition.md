> Warning: This function is deprecated in version `3.0.0`!

`RSGTransition` is function that brings the animations to your [ReactJS](https://reactjs.org/) app. <br />
It returns an object with CSS animation styles (`transition`, `transform`, ect.) with the following syntax, supported in all browsers:
```
RSGTransition(style, time, type)
```
You can use the `RSGTransition` function with your components by calling it in the `style` prop, like this:
```
<MyComponent style={RSGTransition(style, time, type)}>children</MyComponent>
```

> You must set `time` argument, otherwise the animation won't be displayed.

<!--
> If you don't want to set type don't set third argument <br>
Example: RSGTransition("background", "5s") - without type <br>
Actually type will be set to ease by default <br>
style = "background", time = "5s", type = "ease" <br>
That works, because in sources there is type = "" - RSGTransition(style, time, type = "ease"); <br>
[View source here](https://github.com/Devs123/rsg-components/blob/master/lib/RSGTransition.js#L1)
-->

## Examples: ##
__Only time:__
```
<RSGButton style={ RSGTransition(null, "6s") }>RSGButton</RSGButton>
```
__Style and time:__
```
<RSGButton style={ RSGTransition("width", "7s") }>RSGButton</RSGButton>
```
__Time and type:__
```
<RSGButton style={ RSGTransition(null, "9s", "linear") }>RSGButton</RSGButton>
```
__Time, type and style:__
```
<RSGButton style={ RSGTransition("background", "5s", "ease-in-out") }>RSGButton</RSGButton>
```