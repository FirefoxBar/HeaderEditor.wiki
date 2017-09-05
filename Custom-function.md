# Summary

Use custom functions to achieve more flexible functionality. So far, custom functions can be used in the following events: redirect request, modify the request headers, modify the response headers.

Custom functions are also limited by matching rules and exclusion rules. Only requests that meet the matching rules and do not satisfy the exclusion rule are processed by the custom function.

The priority of the custom function is not determined. It may be possible to customize the function earlier than the normal rule to the request, or it may be later. The order of execution of multiple custom functions is also variable.

When you can use normal rules to complete the case, please try to use the general rules, rather than custom function

Custom function writing does not include the function head and tail, including only the function body. which is:

```javascript
function(val) { // does not include this line
// some codes
} // does not include this line
```

The custom function will only pass in a parameter val, and the return type will be different depending on the type.

# Redirect request

Pass the string with the full URL, if the function is not processed to return NULL or the original argument. For example, the following code will add a `_test` to every request:

```javascript
if (val.includes('_test.')) {
	return val;
}
let a = val.lastIndexOf('.');
if (a < 0) {
	return val;
} else {
	return val.substr(0, a) + '_test' + val.substr(a);
}
```

# Modify the request headers and response headers

The incoming parameter is an array containing all header information in the following format: `[{"name: "header name", "value": "header content"} ... ]`.

Because JS is passed when the Object is passed, the custom function does not need any return value, only need to modify the incoming parameters to take effect. For example, this code will add ` HE/2.0.0` to the end of `User-Agent`:

```javascript
for (let a in val) {
	if (val[a].name.toLowerCase() === 'user-agent') {
		val[a].value += ' HE/2.0.0';
		break;
	}
}
```