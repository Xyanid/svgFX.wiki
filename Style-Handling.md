# Style Handling
Since SVG offers three ways to style an element, there is a certain rule which style is prioritized and how styles are combined.

## The three ways to style
1. Via presentation attributes, these are simply attributes directly inside the svg element, such as stroke or fill. All those attributes together will form a style.
2. Via the style attribute, this means the svg element has a direct style.
3. Via the class attribute, this means the svg element references an existing style.

In the current implementation presentation attriubtes are preferred, followed by the style attribute and then the class attribute. This means that the style attribute can not overwrite style properties provided by the presentation attriubtes. It can however add style properties which are not found in the presentation attributes yet, the same is true for the class attribute.

## Example 
To illustrate this we will take the following svg file.
```xml
<svg width="120" height="220" viewPort="0 0 120 120" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <style type="text/css" >
      st0 {fill:#00cc00;stroke: #000066;stroke-width:50;}
    </style>
    <rect fill:"#000000" style="fill:#111111;stroke:222222"/>
</svg>
```
The above file will provide the following style properties for the rect element.
* fill:#000000; - which is retrieved from the presentation attribute 
* stroke: #222222; - which is provided by the style attribute
* stroke-width:50; - which is provided by the class attribute




