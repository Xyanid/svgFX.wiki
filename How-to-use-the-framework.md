The heart of the framework is the SVGParser, which will convert a given svg file in a javaFX Group which contains all the data contained in the provided svg file. 

# Using the SVGParser
Using the SVGParser is straight forward, the following example the data of an svg file.
```
SVGParser parser = new SVGParser()
parser.parse(file);
Group result = parser.getResult();
parser.clear();
```
As long as `parser.clear();` has not yet been called, a call of `parser.getResult();` will always return the last result of the svg file that was parsed before.

Also while the parser is not yet done parsing, a call to `parser.parse(file);` will result in an SVGException being thrown.

# Quick Example using the SVGGroup
Currently the framework contains a SVGGroup which already has the ability to load svg data from a file. However this element will be moved into an own framework once the I get the framework fully functional.

In your FXML use the SVGGroup like this, note that you will need to import the group 
```xml
<?import de.saxsys.svgfx.core.*?>
...
<SVGGroup fx:id="svgGroup" GridPane.halignment="CENTER" GridPane.rowIndex="1" GridPane.valignment="CENTER" />
...
```
In your CSS style there are different ways to configure the path to the svg file you want to load.

##### Direct link
This is a direct link to the svg file you want to load.
```xml
#svgGroup {
	-saxsys-svg-url: "D:\svg\maximize.svg";
}
```
##### Resource folder
This will look up the file in the path of the resource folder.
```xml
#svgGroup {
	-saxsys-svg-url: "svg/maximize.svg";
}
```