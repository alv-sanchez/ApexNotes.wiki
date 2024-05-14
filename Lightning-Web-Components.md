The beauty of adhering to web standards is simplicity. You don't need to ramp up on quirks of a particular framework. You simply create components using HTML, JavaScript, and CSS.

```HTML
<template>
  <input value={message}></input>
</template>
```
```javascript
import { LightningElement } from 'lwc'; 
export default class App extends LightningElement { 
  message = 'Hello World'; 
}
```
```CSS
input {
  color: blue;
}
```