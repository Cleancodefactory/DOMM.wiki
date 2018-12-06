## Classes

* `DOMMNode.classes(className {String} | classNames {String[]})` - Sets the class name of an element (the value of an element's class attribute).

    ```javascript
    var dommNode = new DOMMNode('<div>');
    var firstClass = 'firstClass';
    var secondClass = 'secondClass';
    var thirdClass = 'thirdClass'
    var multiClassString = 'newClass1 newClass2';
    var arr = [firstClass, secondClass, thirdClass];

    dommNode.classes(multiClassString); // className: "newClass1 newClass2"
    dommNode.classes(arr); // className: "firstClass newClass1 newClass2 secondClass thirdClass"
    ```

* `DOMMNode.classes(): {String[]}` - ...

    ```javascript
    dommNode.classes(); //=> ["firstClass", "newClass1", "newClass2", "secondClass", "thirdClass"]
    ```

* `DOMMNode.toggleClasses(className {String} | classNames {String[]})` - Toggles the class/classes specified.  

    ```javascript
    var dommNode = new DOMMNode("<div>");
    var singleClassName = 'toggledClass';
    var singleClassName2 = 'toggledClass2';
    var multipleClasses = 'toggledClass1 toggledClass2';

    var classNamesArr = [singleClassName, singleClassName2];
    dommNode.toggleClasses(singleClassName); // className: "toggledClass"
    dommNode.toggleClasses(singleClassName); // second call removes class -> className: "toggledClass"
    dommNode.toggleClasses(multipleClasses); // className: "toggledClass1 toggledClass2"
    dommNode.toggleClasses(multipleClasses); // className: ""
    dommNode.toggleClasses(classNamesArr); // className: "toggledClass toggledClass2"
    dommNode.toggleClasses(classNamesArr); // className: ""
    ```

* `DOMMNode.removeClasses(className {String} | classNames {String[]})` - If the method is called without parameters, the "class" attribute is removed. Else all specified classes are removed.

    ```javascript
    var dommNode = new DOMMNode("<div>");
    var firstClassToBeRemoved = 'beRemoved1';
    var secondClassToBeRemoved = 'beRemoved2';
    var classToStay = "toStay";
    var classesToBeRemoved = firstClassToBeRemoved + ' ' + secondClassToBeRemoved;
    var classArray = [firstClassToBeRemoved, secondClassToBeRemoved];

    dommNode.classes(classToStay, firstClassToBeRemoved, secondClassToBeRemoved); // className: "beRemoved1 beRemoved2 toStay"
    dommNode.removeClasses(firstClassToBeRemoved, secondClassToBeRemoved); // className: "toStay"
    ```

* `DOMMNode.hasClasses(className {String} | classNames {String[]}): {Boolean}` - Checks if element has the specified class or classes.

    ```javascript
    var dommNode = new DOMMNode('<div>');
    var firstClass = 'firstClass';
    var secondClass = 'secondClass';
    var thirdClass = 'thirdClass'
    var multiClassString = 'newClass1 newClass2';
    var arr = [secondClass, thirdClass];

    dommNode.classes(firstClass);
    dommNode.hasClasses(firstClass); // => true
    dommNode.classes(multiClassString); 
    dommNode.hasClasses(multiClassString); // => true
    dommNode.classes(arr); 
    dommNode.hasClasses(arr); // => true
    dommNode.hasClasses('notExisting'); // false
    ```