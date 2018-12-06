## Styles
* `styles(): {Object}` - Returns element's styles as an object.

    ```javascript
    var stylesString = 'color:red; background-color: blue; display:block';
    var dommNode = new DOMMNode('<div>');
    dommNode.styles(stylesString);
    dommNode.styles(); // => Object {background-color: "blue", color: "red", display: "block", length: 3}
    ```

	* `styles(styleKey {String}) : {TODO}`

    ```javascript
    var dommNode = new DOMMNode('<div>');
    var stylesString = 'color:red; background-color: blue';
    dommNode.styles(stylesString); // "<div style="background-color: blue; color: blue;"></div>"
    dommNode.removeStyles('color', 'background-color'); // "<div></div>"
    ```

* `styles(styleKeyValuePair {String} | styleObj {Object})` - Sets style of the element. 

    ```javascript
    var dommNode = new DOMMNode('<div>');
    var stylesString = 'color:red; background-color: blue; display:block';
    dommNode.styles(stylesString); 
    dommNode.styles(); // => Object {background-color: "blue", color: "red", display: "block", length: 3}
    // Set styles with an object passed as a parameter
    var newDommNode = new DOMMNode('<div>');
    var firstStyleValue = "blue";
    var secondStyleValue = "blue";
    var styleObj = {
        'background-color': firstStyleValue,
        'color': secondStyleValue
    };
    newDommNode.styles(styleObj);
    newDommNode.styles(); // => Object {background-color: "blue", color: "blue", length: 2}
    ```

* `getComputedStyles(input {String})` Returns an object that reports the values of all CSS properties of an element after applying active stylesheets and resolving any basic computation those values may contain. 

    ```javascript
    var el = new DOMMNode("<div>");
	el.styles("color", "red").styles("font-size", "1.2em");
	el.getComputedStyles();//CSSStyleDeclaration�{alignContent: "", alignItems: "", alignSelf: "", alignmentBaseline: "", all: "",��}
    ```

* `removeStyles()` - Removes the "style" attribute.

    ```javascript
    var dommNode = new DOMMNode('<div>');
    var stylesString = 'color:red; background-color: blue';
    dommNode.styles(stylesString); // "<div style="background-color: blue; color: blue;"></div>"
    dommNode.removeStyles(); // "<div></div>"
    ```

* `removeStyles(styleName {String})` - Removes one or more style property values specified by names.

* `hide()` - Hides the element (sets the display css property to none).

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.hide();
	dommNode.isVisible();//false
    ```

* `show()` - Shows the element (sets the display css property to none). TODO:

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.hide();
	dommNode.isVisible();//false
    ```

* `offset()` - Returns the offset coordinates of a DOMMNode

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.offset()
    ```

* `focus()` - Returns the offset coordinates of a DOMMNode

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.focus();
    ```