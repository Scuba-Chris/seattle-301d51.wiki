# Read 02: jQuery, Events, and The DOM

1. Find elements using CSS selector - $('li.hot') selects all li elements with the class of hot
2. Using the elements $('li.hot').addClass('complete'); this adds a new parameter to the class attribute
3. $('li').html('Updated'); - this will update all of the li in the content

## Basic selectors 
* ( * ) - all elements
* ( element ) - all elements with with the same element name
* ( #id ) - the element that has the same exact id name
* ( .class ) - elements that have the assigned class name
* ( selector1, selector2 ) - elements that have more than one selector 

## effects and animations
### Basic
.show()
.hide()
.toggle()

### Fading
.fadeIn()
.fadeOut()
.fadeTo()
.fadeToggle()

### Sliding
.slideDown()
.slideUp()
.slideToggle()

### Custom
.delay()
.stop()
.animate()

## Events
create event listeners for each element

### Document
.ready()
.load()

### User Interaction
.on()





