## Handlebars
0. Adding it to your project: 
* From CDN:
  `<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>` 
1. Templates
* HTML:
  ```
  <!--This is our template. -->
  <!--Data will be inserted in its according place, replacing the brackets.-->
  <script id="address-template" type="text/x-handlebars-template">
    <p>You can find me in {{city}}. My address is {{number}} {{street}}.</p>
  </script>

  <!--Your new content will be displayed in here-->
  <div class="content-placeholder"></div>
* JS:
  ```
  $(function () {
   // Grab the template script
   var theTemplateScript = $("#address-template").html();

   // Compile the template
   var theTemplate = Handlebars.compile(theTemplateScript);

   // Define our data object
   var context={
     "city": "London",
     "street": "Baker Street",
     "number": "221B"
   };

   // Pass our data to the template
   var theCompiledHtml = theTemplate(context);

   // Add the compiled html to the page
   $('.content-placeholder').html(theCompiledHtml);
   });
2. Expressions
* {{ }} get HTML escaped by Handlebars
* {{{ }}} do not get HTML escaped
3. Context
* The context object contains all the properties necessary in the template
* Helpers like #each or #with modify the template, so that you can access the properties of the iterated object directly
  * ```
    {{#each people}}

    <!-- Here the context is each individual person. So we can access its properties directly: -->
    <p>{{firstName}} {{lastName}}</p>

    {{/each}}
4. Helpers
* HTML:`{{capitalize this.name}}`
* Js:
  ```
  // Register a helper
  Handlebars.registerHelper('capitalize', function(str){
    // str is the argument passed to the helper when called
    str = str || '';
    return str.slice(0,1).toUpperCase() + str.slice(1);
  });
5. Block helpers: require opening and closing tags
* HTML: `{{#uppercase}} konami {{/uppercase}}`

## Flexbox
* Properties for the parent (flex container)
  * display: `display: flex;`
  * flex-direction: `flex-direction: row | row-reverse | column | column-reverse;`
  * flex-wrap: `flex-wrap: nowrap | wrap | wrap-reverse;`
  * justify-content: `justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe;`
  * align-items: `align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;`
  * align-content: `align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;`
* Properties for the children (flex items)
  * order: `order: <number>;` assign an integer to each item in the flexbox for their order of appearance
  * flex-grow: `flex-grow: <number>;` assign proportional ratio to other items in flexbox
  * flex-shrink: `flex-shrink: <number>;` gives an item the ability to shrink if necessary 
  * flex-basis: `flex-basis: <length> | auto; /* default auto */` defines the default size of an element before the remaining space is distributed
  * flex: `flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ]` This is the preferred method, because it sets the parameters intelligently
  * align-self: `align-self: auto | flex-start | flex-end | center | baseline | stretch;`allows the default alignment (or the one specified by align-items) to be overridden for individual flex items
## Flexbox Froggy
  * good exercise in implementing flexbox
  * also check out [Grid Garden](https://codepip.com/games/grid-garden/)