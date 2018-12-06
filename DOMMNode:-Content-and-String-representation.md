## Content
* `DOMMNode.innerHtml(argument {String | HTML})` - Sets the HTML content of a DOMMNode element.

    ```javascript
    var htmlString = '<p>This is a paragraph!</p>';
    var dommNode = new DOMMNode('<div>');
    dommNode.innerHtml(htmlString);
    // => DOMMNode {_node: div}
    //      ...
    //      innerHTML: "<p>This is a paragraph!</p>"
    ```

* `DOMMNode.innerHtml(): {String}` - Calling `.html()` without argument returns the inner HTML content. 

    ```javascript
    dommNode.innerHtml()
    // => "<p>This is a paragraph!</p>"
    ```

* `DOMMNode.text(text {String}): {String}` - Sets text to the curent node. IMPORTANT: If there are any nodes existing as children they will be erased! 

    ```javascript
    var dommNode = new DOMMNode('<div>');
    var simpleText = 'This is simple text.';
    // => DOMMNode {_node: div}
    //      ...
    //      innerHTML: "This is simple text."
    ```

* `DOMMNode.text(): {String}` - Calling the method without parameters returns the DOMMNode's text content.

    ```javascript
	var dommNode = new DOMMNode('<div>');
    dommNode.text('This is simple text.');
    dommNode.text();
    // => "This is simple text."
    ```

* `getNative(): {The native node}` - Returns the native node (_node).

    ```javascript
    var dommNode = new DOMMNode("<div>");
	var native = dommNode.getNative();//<div></div>

### String representations
* `DOMMNode.toString(): {String}` - Returns the outer html of the node.

    ```javascript
    var dommNode = new DOMMNode('<div>').text('Node');
    console.log(dommNode.toString()); // <div>Node</div>
    ```

* `DOMMNode.outerHtml(): {String}` - Returns the outer html of the node.

    ```javascript
    var dommNode = new DOMMNode('<div>').text('Node');
    console.log(dommNode.outerHtml()); //<div>Node</div>
    ```
    