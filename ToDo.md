# ToDo
The current Todo list for the lib contains the following items:
* [Implement styles which reference element classes](https://github.com/Xyanid/svgFX/wiki/ToDo#implement-styles-which-reference-element-classes)
* [Support percentage based values](https://github.com/Xyanid/svgFX/wiki/ToDo#support-percentage-based-values)
* [Support text elements](https://github.com/Xyanid/svgFX/wiki/ToDo#support-text-elements)


## Implement styles which reference element classes
Currently an element can reference a style via its _class_ attribute. It should however be possible to also define styles which are to be applied on certain element classes, thus these styles are not directly referenced.
```xml
<svg width="120" height="220" viewPort="0 0 120 120" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <style type="text/css" >
    <![CDATA[
      rect.rectClass {
        stroke: #000066;
        fill:   #00cc00;
      }
      circle.circleClass {
        stroke: #006600;
        fill:   #cc0000;
      }
    ]]>
    </style>
    <rect class="rectClass" x="10" y="10" width="100" height="100"/>
    <circle  class="circleClass"   cx="40" cy="50" r="26"/>
</svg>
```
The above would style a every rect and circle using he provided styles.

## Support percentage based values
Currently it is not possible to set percentage based values. For example the following svg data would lead to an error.
```xml
<svg width="120" height="220" viewPort="0 0 120 120" version="1.1" xmlns="http://www.w3.org/2000/svg">
    <rect class="rectClass" x="10" y="10" width="10%" height="10%"/>
</svg>
```

## Support text elements
Currently text elements are not supported, hence the following text would not be displayed.
```xml
<svg xmlns="http://www.w3.org/2000/svg"
     width="100px" height="30px" viewBox="0 0 1000 300">

  <text x="250" y="150" 
        font-family="Verdana" 
        font-size="55">
    Hello, out there
  </text>

  <!-- Show outline of canvas using 'rect' element -->
  <rect x="1" y="1" width="998" height="298"
        fill="none" stroke-width="2" />
</svg>
```