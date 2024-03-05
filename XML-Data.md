# XML Data
## Standard XML Information
Here is what a standard XML file looks like:
```xml
<SubTexture name=”idle0000” x=”0” y=”0” width=”50” height=”100”>
<SubTexture name=”idle0001” x=”50” y=”100” width=”50” height=”100”>
```
See how on each line it starts with a “<” and ends with a “>”, that describes each frame in the spritesheet.
More specifically “name” describes the name of the frame, note that each name has a prefix (which is just a word that comes before). In this case the name is “idle” the numbers that come after describe which frame in the “idle” animation it is. Next is “x” and “y”, these properties describe where in the spritesheet the image is found. Lastly there is “width” and “height”, these describe how wide and tall the image is. Just to clarify, if you find extra stuff such as “frameX” or “frameWidth” that would describe the size of the frame. To explain, the image might be a specific size but you might want the image to be a little bit smaller or a little bit to the left, those frame properties is what changes that.
## Specific XML Data [Unfinished]
Here is the part where I would show off a working example of XML data from the engine (specifically the XML for the default note skin):
```xml
<!-- insert xml data here -->
```
