Now you must be wondering, what’s the difference between Visualforce and Lightning components? Visualforce is page-centric: When you save a record, the Visualforce page interacts with the server and reloads the user interface (UI). The Lightning components framework, in contrast, does much of its work on your device (on the client side, in geek speak). If you want to learn more, check out the [Lightning Web Components for Visualforce Developers](https://trailhead.salesforce.com/content/learn/modules/lwc-for-visualforce-developers) module.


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