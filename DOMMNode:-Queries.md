## Queries
* `contains(element {Node | DOMMNode}): {Boolean}` - Checks if the input element is contained in the current node. It works by calling the `_node.contains(otherNode)` method on the wrapped ___node__ object, and returns the result. You can read more about the `contains()` method <a href="https://developer.mozilla.org/en-US/docs/Web/API/Node/contains" target="_blank">here</a>. 

    ```javascript
    var parent = new DOMMNode('<div>')
    var child = new DOMMNode('<span>').text('Child')

    parent.append(child)
    parent.innerHtml() //"<div><span>Child</span></div>"
    parent.contains(child) //true
    ```   

* `select(selector {String}): {DOMMNodeCollection}` - Returns the elements from the current node that match the selector. Beneath, it returns the results of a `Sizzle(selector)` call on the wrapped ___node__ object, as a `DOMMNodeCollection`. 

    ```javascript
    var parent = new DOMMNode('<div>')
    var childA = new DOMMNode('<span>').text('ChildA')
    var childB = new DOMMNode('<span>').text('ChildB').id('childBId')
    var childC = new DOMMNode('<span>').text('ChildC').classes('childCClass')

    parent.append(childA, childB, childC)
    //DOMMNode {_node: div}
    parent.innerHtml() //"<div><span>ChildA</span><span id="childBId">ChildB</span><span class="childCClass">ChildC</span></div>"
    parent.select("#childBId") //DOMMNodeCollection {0: span#childBId, _isImmutable: true, length: 1}
    parent.select(".childCClass") //DOMMNodeCollection {0: span.childCClass, _isImmutable: true, length: 1}
    ```  

* `select(selector {String}, nearest {Boolean}): {DOMMNodeCollection}` - Return the nearest elements in the current node that match the selector. The nearest means that it will return nodes from the closest level of the tree. See the example below.

    ```javascript
    var parent = new DOMMNode('<div>')
    var childA = new DOMMNode('<span>').text('ChildA')
    var childB = new DOMMNode('<span>').text('ChildB').classes('searchedClass')
    var childOfChildB = new DOMMNode('<div>').text('ChildOfChildB').classes('searchedClass')

    childB.append(childOfChildB);
    parent.append(childA, childB)
    parent.innerHtml() //"<div><span>ChildA</span><span class="searchedClass">ChildB<div class="searchedClass">ChildOfChildB</div></span></div>"

    parent.select(".searchedClass", true) //DOMMNodeCollection {0: span.searchedClass, _isImmutable: true, length: 1} 
    //Note: here the result is only the ChildB because it is closest to the parent. If the nearest is false the result will be both chilB and childOfChildB. Here childB is direct descendant and is on the first level. The childOfChildB is direct descendant of childB which, from parent's perspective is one level down -> second level. if childOfChildB has child it will be third level from the parent's node perspective and so on.
    ```  

	* `selectNearest(selector {String}): {DOMMNodeCollection}` - Return the nearest elements in the current node that match the selector. The nearest means that it will return the nodes from the closest level of the tree. See the example below.

    ```javascript
    var parent = new DOMMNode('<div>')
    var childA = new DOMMNode('<span>').text('ChildA')
    var childB = new DOMMNode('<span>').text('ChildB').classes('searchedClass')
    var childOfChildB = new DOMMNode('<div>').text('ChildOfChildB').classes('searchedClass')

    childB.append(childOfChildB);
    parent.append(childA, childB)
    parent.innerHtml() //"<div><span>ChildA</span><span class="searchedClass">ChildB<div class="searchedClass">ChildOfChildB</div></span></div>"

    parent.selectNearest(".searchedClass") //DOMMNodeCollection {0: span.searchedClass, _isImmutable: true, length: 1} 
    //Note: here the result is only the ChildB because it is closest to the parent. If the nearest is false the result will be both chilB and childOfChildB. Here childB is direct descendant and is on the first level. The childOfChildB is direct descendant of childB which, from parent's perspective is one level down -> second level. if childOfChildB has child it will be third level from the parent's node perspective and so on.
    ``` 