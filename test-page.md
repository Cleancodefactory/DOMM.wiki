<!--[ToC]-->
# The DOM Management Library
<!-- newpage(Introduction) -->

<!--## Main Functionality-->
Currently we are using `$$()` as an alias to our library as main functional point which is `DOMM.query()`. You can access existing elements in the DOM tree or create elements, add them or manipulate as you like with this alias. The DOMM library uses DOMMNode and DOMMNodeCollection as its main components so everything you do with the $$() alias will basicly lead you to the usage of DOMMNode or DOMMNodeCollection and its methods.

See the below examples to understand more about how it is used.
<!--Clarify what alias we will use for the library-->
<!--//Review this ->-->
`$$()` is alias for `DOMM.query`. Our library provides additional functions which can be seen in the above section after the examples.

### Terminology

From now on, when we speak of collection we will mean DOMMNodeCollection and by Node we will mean DOMMNode. If we have to mention a native node, it will be explained explicitly.

### Examples

```Note
Note: Remember that the execution of $$() will always return DOMMNodeCollection.
```