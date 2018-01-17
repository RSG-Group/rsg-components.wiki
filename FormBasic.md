> `RSGFormBasic` is deprecated in version `3.0.0`

FormBasic by default looks like this:

![https://github.com/Devs123/rsg-components/blob/master/images/RSGFormDefault.png](https://github.com/Devs123/rsg-components/blob/master/images/RSGFormDefault.png)

You can use basic login form with the following code:

```
import React                  from 'react';
import ReactDOM               from 'react-dom';
import { RSGFormBasic }       from 'rsg-components';

var app = document.getElementById('app');
ReactDOM.render(
  <div>
    <RSGFormBasic></RSGFormBasic>
  </div>,
  app
);
```

With `RSGFormBasic` you can send the information to the server side of your web application<br>
```
<RSGFormBasic action={'test'}></RSGFormBasic>
```

![https://github.com/Devs123/rsg-components/blob/master/images/FormURL.png](https://github.com/Devs123/rsg-components/blob/master/images/FormURL.png)

> This method is insecure and outdated, that's why we deprecated it.