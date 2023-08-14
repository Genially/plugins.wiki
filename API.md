Your plugin class receives two elements on the constructor: the raw configuration object and an instance of a GeniallyEngine.

Here are some relevant methods:

## `setInterval` | `clearInterval` | `setTimeout` | `clearTimeout`

You should use these methods instead of the global ones, on a restricted environments these are guaranteed to work. Check out [[Limitations|Limitations]].

## `addEventListener(id: string, eventName: string, callback)`

Adds an event listener to an item. Available events are:

- `visible`: when an item appears
- `click`: when an item is clicked
- `onDrop`: item is dropped
- `onDragStart`: event is being dragged

## `findElementsByTagAndType(id: string, itemType: string)`

This locates an element and creates the appropriate item class for it, with extra methods.

For example, finding an SVG with this method will let you configure its color.