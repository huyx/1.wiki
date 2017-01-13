Chrome DevTools

* https://developers.google.com/web/tools/chrome-devtools/
* https://developers.google.com/web/tools/chrome-devtools/shortcuts
* https://developers.google.com/web/tools/chrome-devtools/javascript/
* https://developers.google.com/web/tools/chrome-devtools/console/command-line-reference
* https://developers.google.com/web/tools/chrome-devtools/network-performance/resource-loading
* https://developers.google.com/web/tools/chrome-devtools/network-performance/understanding-resource-timing

Chrome Settings

* chrome://flags/#enable-devtools-experiments

Operations

* Main Menu > Settings > Shortcuts
* Source > Snippets

Shortcuts

* F12,Ctrl+Shift+I
* F1		Settings
* ESC		Open/Close drawer tabs(Console, ...)
* Ctrl+Shift+C
* Ctrl+Shift+J
* Ctrl+Shift+P	Command Menu
* Ctrl+F,Ctrl+Shift+F
* Ctrl+O,Ctrl+P
* Ctrl+Enter

Console

```js
console.group("Authentication phase");
console.groupCollapsed("Authenticating user '%s'", user);
console.log("Authenticating user '%s'", user);
console.assert(list.childNodes.length < 500, "Node count is > 500");
console.log("%s has %d points", "Sam", 100);
console.table([{a:1, b:2, c:3}, {a:"foo", b:false, c:undefined}]);
console.table([[1,2,3], [2,3,4]]);

console.time("Array initialize");
console.timeEnd("Array initialize");
console.timeStamp("Adding result");

console.clear()
console.count(label)
console.dir(object)
console.trace(object)

$('code') // Returns the first code element in the document.
$$('figure') // Returns an array of all figure elements in the document.
$x('html/body/p') // Returns an array of all paragraphs in the document body.

monitorEvents(document.body, "click");
unmonitorEvents(document.body);
```