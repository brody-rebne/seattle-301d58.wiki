# SMACSS and Responsive Web Design

## Responsive Web Design

- Responsive design essential for multiplatform web
- Responsive pages will scale or even shift layout to window size
- "Adaptive" refers to designs which are easy to change, but must be changed manually
- Mobile layouts are an entirely separate layout designed for mobile view
- Units like `vm` or `vmin` are used to size elements relative to the viewport
- Media queries, formatted as `@media (conditional: value) {styling}` are used to create a function-like conditional styling block
- Media queries can be used to restructure page layout based on viewport size or other conditionals
- Most design is done mobile-first, to optimize load times for mobile devices and to plan for a mobile-browsing majority
- Dynamic content can be scaled by adding properties to the viewport in `<head>`
- Less dynamic content can be scaled using padding calculated off of the viewport's aspect ratio

## Floats

- The `float` property is used to wrap the flow of elements around a particular element
- While less powerful or effective than Flexbox or Grid layout tools, they can still be used to build layouts effectively
- Elements can be floated to the left or right
- Two elements can be floated one left and one right to create a simple two column layout
- If an element contains only floated child elements its height will collapse to 0