# jQuery, Events, and The DOM

## jQuery

- jQuery is a JS library used for finding and manipulating HTML
- Uses CSS selector syntax to reference elements
- Includes special methods to manipulate DOM content
- Common methods include things like `.addClass()`, `.text()`, and `.attr()`
- Doesn't add any functionality on top of pure JS, only makes common tasks simpler and more concise
- When selecting multiple elements, jQuery will return an object, called a "matched set" or "jQuery selection"
- For a set of values, use array index syntax to return a single element
- Many jQuery methods used to return data, such as `.text()`, can also be used to set that data (`.text('new text here')`)
- jQuery methods can be chained using repeated dot notation
-`$(document).ready(function() {});`, or `$(function() {});` for short, prevents the code from running before the page is fully loaded
- This prevents situations where jQuery tries to select DOM elements which do not yet exist
- Elements can be inserted into the DOM with `.before()` or `.after()` (indicatively named, called on existing element with new content passed in)
- Content can be inserted into an element using `.prepend()` (in front of existing content) or `.append()` (at the end)
- jQuery can also add, edit, or remove attributes or CSS properties on an element
- `.each()` can replicate the functionality of a loop on a matched set
- jQuery can also be used to add event listeners to DOM elements
- jQuery event handlers can "delegate" events, allowing them to be applied to JS-created elements
- jQuery can also be used to create CSS animations easily
- The jQuery library can be sourced externally via a CDN
- The library should generally be loaded at the bottom of the `<body>` element, for best load times and low risk of loading conflicts