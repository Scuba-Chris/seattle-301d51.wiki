## What is "Float"?

* Float is a CSS positioning property. To understand its purpose and origin, we can look to print design. In a print layout, images may be set into the page such that text wraps around them as needed. This is commonly and appropriately called "text wrap".

* Absolutely positioned page elements are removed from the flow of the webpage, like when the text box in the print layout was told to ignore the page wrap.

## What are floats used for?

* Aside from the simple example of wrapping text around images, floats can be used to create entire web layouts.

## Problems with Floats

* Pushdown is a symptom of an element inside a floated item being wider than the float itself

* Double Margin Bug - Another thing to remember when dealing with IE 6 is that if you apply a margin in the same direction as the float, it will double the margin. Quick fix: set display: inline on the float, and don't worry it will remain a block-level element.

## Alternative

* Faux Absolute Positioning - technique that in many ways combines the flexibility of floats with the strength of absolute positioning









