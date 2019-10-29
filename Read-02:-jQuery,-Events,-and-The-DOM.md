## Read 02: jQuery, Events, and The DOM

### jQuery General Info
* jQuery makes it simpler to select elements ($('div')...)
* jQuery has lots of built in methods for performing actions on the selected item(s) 
  * $('div').addClass('example')
* jQuery is cross compatible with most major browsers, so you can handle events without accounting for browser variances.

### Getting started
* jQuery should only be run after the document is loaded
  * $(document).ready(function() { // insert jQuery here }
  * Abbreviated: $(function() { // insert jQuery here });
* Variables containing a jQuery object are often preceded with the '$' character 
  * let $listItems = $('li');
* jQuery medthods applied to a selector containing multiple elements will perform an implicit loop on all the elements
* jQuery methods can be chained together to perform multiple operations in sequence
  * $( 'l i [i d!="one"] ') . hide() . delay(SOO) . fadeln(1400);

### Getting Content
* .html(): returns HTML content of element(s); can also be used to assign HTML content
* .text(): return text content of element(s); can also be used to change text content

### Adding elements
* .before(): adds an element passed as an argument before calling element
* .after(): adds an element passed as an argument after the calling element
* .prepend(): adds an element passed as an argument as the calling element's first child
* .append(): adds an element passed as an argument as the calling element's last child

#### Ducket pg. 302 - 305 is a great cheat sheet

### Attributes
* .attr(): get or set attributes
* .removeAttr(): remove a specified attribute
* .addClass(): add the specified class
* .removeClass(): removed the specified class

### CSS
* .css(): allows you to access and modify css
  * .css('<css property>','value'[,]);

### Effects and Animations
* effects: reference pg. 332
* animation: .animate( properties [, duration ] [, easing ] [, complete ] ) pg. 334

### Working with elements
* .each(callback): allows you to perform a callback on each element in a set

### Handling events
* .on('<event>', function(){}): .on() is used to handle all events

### Referencing jQuery in a site
* use the Google CDN: <script src=" //ajax .googl eapi s . com/ ajax/l i bs/ jquery / 1.10 . 2/ jquery .min. js "></ script>
* place the script tag at the very end of the body

## 6 Reasons for Pair Programming
1. Greater efficiency - two minds are greater than one
2. Engaged collaboration - more engaging and leads to greater focus
3. Learning from peers - everyone has a different approach to problem solving
4. Exercises social skills - successful pair programming is dependent on fluid communication
5. Improves job interview readiness - more familiar with verbalizing code with other people
6. Work environment readiness - pair programming common in workplace