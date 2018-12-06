* `DOMMNode (element {String | Node}): {DOMMNode}` (Constructor method) - You can create new **DOMMNode** instances, either by directly providing the DOM node wrapped, or a string in the format: `<tag_name/>`, which will result in the...

    ```javascript
    var n = new DOMMNode(document.createElement("tag-name")); //=> a new DOMMNode with _node == <tag_name>
    var invalid = 3;
    var n2 = new DOMMNode(invalid); //=> creates a dummy node, with _node = null
    var n3 = new DOMMNode("<div>"); //=> a new DOMMNode with _node == <div>
    ```

* `remove()` - Removes the element, referenced in the [___node__](#the-_node-field) field from the document tree. 
Note: If a node/child of the removed node is saved in a variable, the variable will still keep the node. However the node will be removed from the respective DOM Tree/Node. See the last few rows of the example:

    ```javascript
    var node = new DOMMNode('<div>').text('Some Text');
    var child = new DOMMNode('<span>').text('Child Text')

    child.innerHtml() //"<span>Child Text</span>"
    node.append(child)
    node.innerHtml() //"<div>Some Text<span>Child Text</span></div>"

    var childOfChild = new DOMMNode('<a>')

    child.append(childOfChild)
    node.innerHtml() //"<div>Some Text<span>Child Text<a></a></span></div>"

    child.remove()
    node.innerHtml() //"<div>Some Text</div>"

    child //DOMMNode {_node: null}
    childOfChild //DOMMNode {_node: a} <- Note: notice here that a tag is not removed. However it is removed from everywhere else.
    ```

* `detach()` - Removes the element from the document tree and returns it. 
    ```javascript
    var parent = new DOMMNode("<div>").text("parent")
	var child = new DOMMNode("<span>").text("child")
	parent.append(child)
	child.detach(); //DOMMNode�{_node: span}
    ```
