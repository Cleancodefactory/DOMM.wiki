## Child Nodes Manipulation

* `append(arg1 [, arg2..., argN] {Node | DOMMNode | string | Array}): {this}` - Appends child/children Nodes in the DOMMNode. This method can append multiple elements. The type of the elements can be a native Node, DOMMNode or string (text element).

    ```javascript
        //With single DOMMNode as argument:

        var toAppendTo = new DOMMNode("<div>");
        var toBeAppended = new DOMMNode("<span>").classes("toBeAppended");
        var result = toAppendTo.append(toBeAppended);
        result.outerHtml(); //"<div><span class="toBeAppended"></span></div>"

        //With multiple DOMMNode-s as argument, separated by comma

        var toAppendTo = new DOMMNode("<div>");
        var firstToBeAppended = new DOMMNode("<span>").classes("firstToBeAppended");
        var secondToBeAppended = new DOMMNode("<span>").classes("secondToBeAppended");
        var result = toAppendTo.append(firstToBeAppended, secondToBeAppended);
        result.outerHtml(); //"<div><span class="firstToBeAppended"></span><span class="secondToBeAppended"></span></div>"

    // With native array of DOMMNode elements as argument

        var toAppendTo = new DOMMNode("<div>");
        var firstToBeAppended = new DOMMNode("<span>").classes("firstToBeAppended");
        var secondToBeAppended = new DOMMNode("<span>").classes("secondToBeAppended");
        var arrayOfDOMMNodes = [firstToBeAppended, secondToBeAppended];
        var result = toAppendTo.append([firstToBeAppended, secondToBeAppended]);
        result.outerHtml(); //"<div><span class="firstToBeAppended"></span><span class="secondToBeAppended"></span></div>"

        //With DOMMNodeCollection as argument

        var toAppendTo = new DOMMNode("<div>");
        var firstToBeAppended = new DOMMNode("<span>").classes("firstToBeAppended");
        var secondToBeAppended = new DOMMNode("<span>").classes("secondToBeAppended");
        var dommNodeColl = new DOMMNodeCollection([firstToBeAppended, secondToBeAppended]);
        var result = toAppendTo.append(dommNodeColl);
        result.outerHtml(); //"<div><span class="firstToBeAppended"></span><span class="secondToBeAppended"></span></div>"
    ```

* `prepend(arg1, arg2..., argN {Node | DOMMNode | string | Array}): {this}` - Prepends child/children Nodes in the DOMMNode. This method can prepend multiple elements. The type of the elements can be native Node, DOMMNode and string(text element)

    ```javascript
        var toPrependTo = new DOMMNode("<div>");
        var firstToBePrepended = new DOMMNode("<span>").classes("firstToBePrepended");
        var secondToBePrepended = new DOMMNode("<span>").classes("secondToBePrepended");
        var result = toPrependTo.prepend(firstToBePrepended).prepend(secondToBePrepended);
        result.outerHtml(); //"<div><span class="secondToBePrepended"></span><span class="firstToBePrepended"></span></div>"

        //With array of DOMMNode-s

        var toPrependTo = new DOMMNode("<div>");
        var firstToBePrepended = new DOMMNode("<span>").classes("firstToBePrepended");
        var secondToBePrepended = new DOMMNode("<span>").classes("secondToBePrepended");
        var arrayOfNodes = [firstToBePrepended, secondToBePrepended];
        var result = toPrependTo.prepend(arrayOfNodes);
        result.outerHtml(); //"<div><span class="firstToBePrepended"></span><span class="secondToBePrepended"></span></div>"

        //With DOMMNodeCollection as argument

        var toPrependTo = new DOMMNode("<div>");
        var firstToBePrepended = new DOMMNode("<span>").classes("firstToBePrepended");
        var secondToBePrepended = new DOMMNode("<span>").classes("secondToBePrepended");
        var dommNodeCollection = new DOMMNodeCollection(firstToBePrepended, secondToBePrepended);
        var result = toPrependTo.prepend(arrayOfNodes);
		result.outerHtml()//"<div><span class="firstToBePrepended"></span><span class="secondToBePrepended"></span></div>"
    ```

* `appendTo(element {DOMMNode | Node | DOMMNodeCollection | query string}): {this}` - Appends the current DOMMNode as a child to DOMMNode, DOMMNodeCollection or DOMM query result. When DOMMNodeCollection is used as target, the first element of the collection will be considered as the target.

    ```javascript
        //Overload with target as DOMMNode

        var node = new DOMMNode('<div>').text('Some Text');
        var target = new DOMMNode('<span>').text('Target');
        
        node.appendTo(target)
        target.asHtml() //"<span>Target<div>Some Text</div></span>"

        //Overload with target as DOMMNodeCollection

        var dnc = new DOMMNodeCollection();
        var fe = new DOMMNode("<div>").classes("fe");
        var se = new DOMMNode("<div>").classes("se");
        var ze = new DOMMNode("<div>").classes("ze");
        dnc = fe.appendTo(dnc);
        dnc = se.appendTo(dnc);
        dnc = ze.prependTo(dnc);
    //DOMMNodeCollection {0: div.ze, 1: div.fe, 2: div.se, _isImmutable: true, length: 3}
    //"<div class="ze"></div><div class="fe"></div><div class="se"></div>"
    ```

* `prependTo(element {DOMMNode | Node | DOMMNodeCollection | query string})`  - Prepends the current DOMMNode as a child to DOMMNode, DOMMNodeCollection or DOMM query result. When DOMMNodeCollection is used as target, the first element of the collection will be considered as the target.

    ```javascript
        //Overload with target as DOMMNode

        var node = new DOMMNode('<div>').text('Some Text');
        var target = new DOMMNode('<span>').text('Target');
            
        node.prependTo(target)
        target.innerHtml() //"<span><div>Some Text</div>Target</span>"

        //Overload with target as DOMMNodeCollection

        var dnc = new DOMMNodeCollection();
        var fe = new DOMMNode("<div>").classes("fe");
        var se = new DOMMNode("<div>").classes("se");
        var ze = new DOMMNode("<div>").classes("ze");
        dnc = fe.appendTo(dnc);
        dnc = se.appendTo(dnc);
        dnc = ze.prependTo(dnc);
    //DOMMNodeCollection {0: div.ze, 1: div.fe, 2: div.se, _isImmutable: true, length: 3}
    //"<div class="ze"></div><div class="fe"></div><div class="se"></div>"
    ```

* `appendWith(element {DOMMNode | Node | DOMMNodeCollection | query string}): {DOMMNodeCollection}` - Appends the current DOMMNode with the input elements on a DOMMNodeCollection. NOTE: The current node will be APPENDED to the input elements and the collection will be created.

    ```javascript
    var nodeA = new DOMMNode('<div>')
    var nodeB = new DOMMNode('<span>')

    nodeA.appendWith(nodeB) //DOMMNodeCollection {0: div, 1: span, _isImmutable: true, length: 2}
    ```

* `prependWith(element {DOMMNode | Node | DOMMNodeCollection | query string}): {DOMMNodeCollection}` - Prepends the current DOMMNode with the input elements on a DOMMNodeCollection. NOTE: The current node will be PREPENDED to the input elements and the collection will be created.

    ```javascript
    var nodeA = new DOMMNode('<div>')
    var nodeB = new DOMMNode('<span>')

    nodeA.prependWith(nodeB) //DOMMNodeCollection {0: span, 1: div, _isImmutable: true, length: 2}
    ```

* `insertChildBefore(index {Integer}, element {DOMMNode | Node}): {this}` - Inserts element before the child at the input index.

    ```javascript
    var parent = new DOMMNode('<div>')
    var childA = new DOMMNode('<span>').text('ChildA')
    var childB = new DOMMNode('<span>').text('ChildB')
    parent.append(childA, childB)
    var inputChild = new DOMMNode('<span>').text('inputChild')

    parent.outerHtml() //"<div><span>ChildA</span><span>ChildB</span></div>"
    parent.insertChildBefore(0, inputChild)
    parent.outerHtml() //"<div><span>inputChild</span><span>ChildA</span><span>ChildB</span></div>"
    ```

* `insertChildAfter(index, element {DOMMNode | Node}): {this}` - Inserts element after the child at the input index.

    ```javascript
    var parent = new DOMMNode('<div>')
    var childA = new DOMMNode('<span>').text('ChildA')
    var childB = new DOMMNode('<span>').text('ChildB')
    parent.append(childA, childB)
    var inputChild = new DOMMNode('<span>').text('inputChild')

    parent.outerHtml() //"<div><span>ChildA</span><span>ChildB</span></div>"
    parent.insertChildAfter(0, inputChild)
    parent.outerHtml()//"<div><span>ChildA</span><span>inputChild</span><span>ChildB</span></div>"
    ```

* `getChildren(): {DOMMNodeCollection}` - Gets all direct child nodes of the DOMMNode returned as DOMMCollection.

    ```javascript
    var parent = new DOMMNode('<div>')
    var childA = new DOMMNode('<span>').text('ChildA')
    var childB = new DOMMNode('<span>').text('ChildB')

    parent.append(childA, childB) //DOMMNode {_node: div}
    parent.getChildren() //DOMMNodeCollection {0: span, 1: span, _isImmutable: true, length: 2}
    ```

* `removeChild(child {DOMMNode | Node}): {this}` - Removes existing child element from the current DOMMNode.

    ```javascript
    var parent = new DOMMNode('<div>')
    var child = new DOMMNode('<span>').text('Child')

    parent.append(child)
    parent.contains(child) //true
    parent.outerHtml() //"<div><span>Child</span></div>"

    parent.removeChild(child)
    parent.outerHtml() //"<div></div>"
    parent.contains(child) //false
    ```

* `removeChild(index {Integer}): {this}` - Removes existing child element at the current index from the current DOMMNode.

    ```javascript
    var parent = new DOMMNode('<div>')
    var child = new DOMMNode('<span>').text('Child')

    parent.append(child)
    parent.contains(child) //true
    parent.outerHtml() //"<div><span>Child</span></div>"

    parent.removeChild(0)
    parent.outerHtml() //"<div></div>"
    parent.contains(child) //false
    ```

* `empty(): {this}` - Removes the innerHtml from a DOMMNode

    ```javascript
    var parent = new DOMMNode("<div>");
	var child = new DOMMNode("<span>").text("child");
	parent.append(child);
	parent.innerHtml();//"<span>child</span>"
	parent.empty();
	parent.innerHtml();//""
    ```