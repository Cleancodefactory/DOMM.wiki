### Relatives

* `getPrev(): {DOMMNode}` - Gets the previous sibling of the current node. If there is no previous element it will return DOMMNode with null node.

    ```javascript
    var parent = new DOMMNode('<div>')
    var leftChild = new DOMMNode('<span>').text('Left')
    var middleChild = new DOMMNode('<span>').text('Middle')
    var rightChild = new DOMMNode('<span>').text('Right')

    parent.append(leftChild, middleChild, rightChild)
    parent.outerHtml() //"<div><span>Left</span><span>Middle</span><span>Right</span></div>"

    middleChild.getPrev() //DOMMNode {_node: span}
    middleChild.getPrev().text() //"Left"
    middleChild.getPrev().isReferenceOf(leftChild) //true
    ```

* `getNext(): {DOMMNode}` - Gets the next sibling of the current node. If there is no next element it will return DOMMNode with null node.

    ```javascript
    var parent = new DOMMNode('<div>')
    var leftChild = new DOMMNode('<span>').text('Left')
    var middleChild = new DOMMNode('<span>').text('Middle')
    var rightChild = new DOMMNode('<span>').text('Right')

    parent.append(leftChild, middleChild, rightChild)
    parent.outerHtml() //"<div><span>Left</span><span>Middle</span><span>Right</span></div>"

    middleChild.getNext() //DOMMNode {_node: span}
    middleChild.getNext().text() //"Right"
    middleChild.getNext().isReferenceOf(rightChild) //true
    ```

* `getParent(): {DOMMNode}` - Returns the parent element of the node. If there is no parent element it will return DOMMNode with null node.

    ```javascript
    var parent = new DOMMNode('<div>')
    var child = new DOMMNode('<span>').text('Child')

    parent.append(child)
    parent.innerHtml() //"<div><span>Child</span></div>"
    child.getParent() //DOMMNode {_node: div}
    child.getParent().isReferenceOf(parent) //true
    ```

* `getAllParents(): {DOMMNodeCollection}` - Returns a DOMMNodeCollection with all the parents of the node untill the BODY element. If there is no parent element it will return an empty DOMMNodeCollection.

    ```javascript
    var parent = new DOMMNode("<div>").text("parent");
	var childOfParent = new DOMMNode("<span>").text("child");
	var childOfChild = new DOMMNode("<p>").text("child of child");

	parent.append(childOfParent);
	childOfParent.append(childOfChild);

	var allParents = childOfChild.getAllParents();
	allParents;//DOMMNodeCollection�{0: span, 1: div, _isImmutable: true, length: 2}
	parent.getAllParents();//DOMMNodeCollection�{_isImmutable: true, length: 0}
    ```

* `closestParent(selector): {DOMMNode}` - Returns the closest parrent as a DOMMNode

    ```javascript
    var parent = new DOMMNode("<div>").classes("parent");
	var childOfParent = new DOMMNode("<span>").classes("parent");
	var childOfChild = new DOMMNode("<p>").text("child of child");

	parent.append(childOfParent);
	childOfParent.append(childOfChild);
	childOfChild.closestParent(".parent");//DOMMNode�{_node: span.parent}
    ```

* `clone({Boolean} deep): {DOMMNode}` - Returns a clone of the node

    ```javascript
    var el = new DOMMNode("<div>");
	var cloned = el.clone();
	el.isEqualTo(cloned);//true
	el.isReferenceOf(cloned)//false
    ```

* `isDummy(): {Boolean}` - Checks if the current node is dummy (its _node is null)

    ```javascript
    var dummy = new DOMMNode();
	dummy.isDummy();//true
    ```

* `getElementIndex(): {Integer}` - Gets the index of an element from the subling's perspective 

    ```javascript
    var parent = new DOMMNode("<div>");
	var firstChild = new DOMMNode("<span>");
	var secondChild = new DOMMNode("<span>");
	var thirdChild = new DOMMNode("<span>");
	parent.append(firstChild).append(secondChild).append(thirdChild);
	firstChild.getElementIndex();//0
	secondChild.getElementIndex();//1
	thirdChild.getElementIndex();//2
    ```