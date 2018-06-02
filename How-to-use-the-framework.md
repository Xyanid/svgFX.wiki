The heart of the framework is the SVGParser, which will convert a given svg file in a javaFX Group which contains all the data contained in the provided svg file. 

# Using the SVGParser
Using the `SVGParser` is straight forward, the following example the data of an svg file.
```
SVGParser parser = new SVGParser()
parser.parse(file);
Group result = parser.getResult();
parser.clear();
```
As long as `parser.clear();` has not yet been called, a call of `parser.getResult();` will always return the last result of the svg file that was parsed before.

Also while the parser is not yet done parsing, a call to `parser.parse(file);` will result in an `SVGException` being thrown.

# Using styleableFX
Another library called [styleableFX](https://github.com/Xyanid/styleableFX) facilites the functionality provided by the `SVGParser` into an own component called `SVGGroup`. To learn how to use if follow this [link](https://github.com/Xyanid/styleableFX/wiki/Displaying-svg-files). 