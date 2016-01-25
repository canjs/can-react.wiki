###CanReact.createClass([prototype])

This is similar to `React.createClass` with some important conveniences intended for working efficiently with CanJS and creating self-contained modules. There are a few things to understand when using this extension:

1. `getInitialState` must return an instance of `can.Map` - read more about **can.Map** in the [CanJS docs](http://canjs.com/docs/can.Map.html).
- Within the render method, access all of your data using `this.state.attr()` and your views will be refreshed for you when your data changes. 
- We do not support mixins - mainly because [React discourages it](https://github.com/facebook/react/issues/4023). If you prefer to compose your objects, try out [react-stamp](https://github.com/stampit-org/react-stamp) and let us know that you want us to support composability. Until then, the createClass factory is what you must use.
- You should never call `setState` or `forceUpdate`. If you prefer to update the state manually or control rendering, then do not use this extension - use a plain React.Component (React.createClass) and follow the react docs.

###Example
The following example assumes the following folder structure:

```
app
├── components
│   ├── your-component
│   │   ├── viewmodel.js
│   │   ├── template.jsx
│   │   ├── your-component.js
├── app.js
```
**viewmodel.js**

```js
import Map from "can/map/map";

export default Map.extend({
	define: {
		firstName: {
			value: "Elon"
		},
		lastName: {
			value: "Musk"
		},
		fullName: {
			get() {
				return this.attr("firstName") + " " + this.attr("lastName");
			}
		}
	}
});

```
**your-component.js**

```js
import React from "react";
import CanReact from "can-react";
import ViewModel from "./viewmodel";

export default CanReact.createClass({
	getInitialState (props) {
		return new ViewModel();
	},
	render () {
		return <div>{this.state.attr("fullName")} is the founder of PayPal and Tesla Motors.</div>
	}
});
```
**app.js**

```js
import React from "react";
import ReactDom from "react-dom";
import YourComponent from "./components/your-component/your-component";

ReactDom.render(<YourComponent />, document.getElementById("app"));
```
___
###ViewModel Shorthand

If you do not need to perform any intialization logic during `getInitialState` - then you can put the ViewModel directly on your component prototype and can-react will instantiate your viewmodel for you:

**your-component.js**

```js
import React from "react";
import CanReact from "can-react";
import ViewModel from "./viewmodel";

export default CanReact.createClass({
    ViewModel,
    render () {
        return <div>{this.state.attr("fullName")} is the founder of PayPal and Tesla Motors.</div>
    }
});
```
___
###template Shorthand

If you are using the [steal-jsx](https://github.com/stealjs/steal-jsx) plugin, you can even further reduce your component code by providing a `template` property in leu of the render method:

**template.jsx**

```jsx
<div>{this.state.attr("fullName")} is the founder of PayPal and Tesla Motors.</div>
```

**your-component.js**

```js
import CanReact from "can-react";
import ViewModel from "./viewmodel";
import template from "./template.jsx";

export default CanReact.createClass({
    ViewModel,
    template
});
```
___

#What about ES6 class syntax?
In an effort to prevent the potential for hard-to-trace bugs, we do not allow the use of ES6 class syntax for extending the CanReact component. The main reason for this is that all lifecycle methods (`componentWillMount`, `componentDidMount`, `componentWillUnmount`) would have to call `super()` in order for things to function properly. Failure to do so would result in severe memory leaks and broken functionality. It is impossible to programmatically enforce calls to `super()`, so we require the use of the `createClass` factory method. This may change in the future if users accept the responsibility for calling `super()` themselves.