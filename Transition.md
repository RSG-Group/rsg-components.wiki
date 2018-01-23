> Warning: This function is deprecated in version `3.0.0`!

`RSGTransition` is function that brings the animations to your ReactJS app

The function returns an object with CSS animation styles (`transition`, `transform`). It's syntax looks like this:
```
RSGTransition(style, time, type)
```

> You MUST set time !!!

> If you don't want to set type don't set third argument <br>
Example: RSGTransition("background", "5s") - without type <br>
Actually type will be set to ease by default <br>
style = "background", time = "5s", type = "ease" <br>
That works, because in sources there is type = "" - RSGTransition(style, time, type = "ease"); <br>
[View source here](https://github.com/Devs123/rsg-components/blob/master/lib/RSGTransition.js#L1)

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