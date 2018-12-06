## Properties

* `DOMMNode.properties(propertyName {String}): {String}` - Gets property value.

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.properties('nodeName')//=> "DIV"
    ```

* `DOMMNode.properties(propertyName {String}, propertyValue {Any})` - Sets the property value.

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.properties('textContent', 'New text content');
    // textContent: "New text content"
    ```

* `DOMMNode.hasProperty(propertyName {String}): Boolean`

    ```javascript
    var dommNode = new DOMMNode('<div>');

    dommNode.properties('textContent', 'New text content');
    dommNode.hasProperty('textContent'); // => true
    dommNode.properties('textContent', '');
    dommNode.hasProperty('textContent'); // => false
    ```


## Attributes

* `DOMMNode.id(value {String})` - Sets the value of the "id" attribute. If it is called with an empty string the value is removed.

    ```javascript
    var dommNode = new DOMMNode('<div>');
    dommNode.id('unique');
    // id: "unique"
    ```
    * `DOMMNode.id(): {String}` - Returns the value of "id".
    ```javascript
    dommNode.id();
    // => "unique"
    ```

* `DOMMNode.attributes(): {Object}` - Call without parameters returns object with all attributes. Please note that this object is not a reference of the original attributes object. If you want to make changes on DOMMNode attributes, please pass the changed object to the attributes() method. That way it will change the dom element.

    ```javascript
    var dommNode = new DOMMNode("<span>");

    dommNode.attributes("id", "simple-span");
    dommNode.attributes("data-key", "viewroot");
    dommNode.attributes("data-bind", "{read path=$path}");
    // => Object {data-bind: "{read path=$path}", data-key: "viewroot", id: "simple-span", length: 3}
    ```

* `DOMMNode.attributes(attributeName {String}): {String}` - Gets the value of the attribute specified.

    ``` javascript
    dommNode.attributes('data-key'); // => "viewroot"
    ```

* `DOMMNode.attributes(attributeName {String}, attributeValue {String})` - Sets the value of the attribute specified.

    ```javascript
    dommNode.attributes("data-bind", "{read path=$newPath}");
    // bind: "{read path=$newPath}"
    ```

* `DOMMNode.hasAttributes(attributeName {String} | attributeNames {String[]}): {Boolean}` - ...

    ```javascript
    var attrKey = 'customAttr';
    var attrValue = 'customValue';
    var dommNode = new DOMMNode('<div>');

    dommNode.attributes(attrKey, attrValue);
    dommNode.hasAttributes(attrKey); // => true

    var attrKey2 = 'customAttr2';
    var attrValue2 = 'customValue2';

    dommNode.attributes(attrKey, attrKey2);
    dommNode.hasAttributes(attrKey,attrKey2); // => true
    ```

* `DOMMNode.removeAttributes(attributeName {String} | attributeNames {String[]})` - removes an attribute from the DOMMNode

    ```javascript
    var attrKey = 'customAttr';
    var attrValue = 'customValue';
    var dommNode = new DOMMNode('<div>');

    dommNode.attributes(attrKey, attrValue);
    dommNode.removeAttributes(attrKey);
    dommNode.hasAttributes(attrKey); // => false

    var attrKey2 = 'customAttr2';
    var attrValue2 = 'customValue2';

    dommNode.attributes(attrKey, attrKey2);
    dommNode.removeAttributes(attrKey, attrKey2);
    dommNode.hasAttributes(attrKey,attrKey2); // => false
    ```