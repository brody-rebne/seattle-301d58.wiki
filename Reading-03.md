# Flexbox and Templating

## Handlebars

Handlebars is a JS library for easily rendering HTML through a template, without having to use in-page templates through jQuery. It can be implemented in 3 steps.

1. Adding the library to the site via a script file or CDN. The script should be loaded after jQuery, but, as with any library, before any scripts that use its functionality.

2. Inserting the HTML template. Place a `<script>` tag in the `<head>`, with `type="text/x-handlebars-template"`, and insert the HTML to use as a template. JS-fed placeholders should be notated as `{{textHere}}`, or `{{{nonHtmlEscapedTextHere}}}`. The script tag should be given an ID to allow referencing it easily.

3. Rendering the filled-in template to the page with JS. In the JS file, reference the template's HTML, and create a template variable using `Handlebars.compile(templateHTML)`. Create a context object which assigns string values to the placeholders defined in the curlies before, and then create the completed HTML using `template(context)`. Finally, use any normal methods of rendering that HTML to the page (`.append()`, `.html()`, etc).

## Flexbox

Flexbox is a magical CSS system used to get frogs onto lilypads. It was made in 2009 by some people who decided CSS should work properly. Using straightforward properties on parent boxes and sometimes the individual elements, elements can be justified, aligned, and individually nudged within their container.