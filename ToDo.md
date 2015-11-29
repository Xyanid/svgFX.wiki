# ToDo
The current Todo list for the lib contains the following items:
* [Implement styles which reference element classes](https://github.com/Xyanid/svgFX/wiki/_new#implement-styles-which-reference-element-classes)

## Implement styles which reference element classes
Currently an element can reference a style via its _class_ attribute. It should however be possible to also define styles which are to be applied on certain element classes, thus these styles are not directly referenced.

`<svg width="120" height="220"  
     viewPort="0 0 120 120" version="1.1" 
     xmlns="http://www.w3.org/2000/svg">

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
</svg>`

The above would style a every rect and circle using he provided styles.