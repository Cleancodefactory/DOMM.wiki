## Equals/References

* `isEqualTo(DOMMNode | node)` - Checks if the current node is equal to the one passed as argument.

    ```javascript
    var el = new DOMMNode("<div>");
	var equalEl = new DOMMNode("<div>");
    el.isEqualTo(equalEl);//true
	```
* `isReferenceOf(DOMMNode | node)` - Checks if the current node is equal to the one passed as argument.

    ```javascript
    var el = new DOMMNode("<div>");
	var equalEl = new DOMMNode("<div>");
    el.isReferenceOf(equalEl);//false
	var referenceEl = el;
	referenceEl.isReferenceOf(el);//true
	```

* `is(DOMMNode | node)` - Checks if the current node is equal to the one passed as argument.

    ```javascript
    var dommNode = new DOMMNode('<div>');
	dommNode.is("div");//true
	dommNode.is("span");//false
	```