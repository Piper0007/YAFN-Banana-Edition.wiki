# Adding/Creating Maps
## Making The Map
Every map created will be located in (ReplicatedStorage > Maps). Each map must have a Model as the top most object, and must have a primary part named “Floor”. The “Floor” can just be an invisible part that is solely used as a way the game can figure out what direction the map will face. As a tip, whenever you are building a map you want to build the map around the boombox, you can even go as far as spawning in a dummy where Boyfriend and Dad would stand to help with visualization. It helps that each boombox has a part inside of it named “Floor” and you can duplicate it and put it in the map you are making, as well as set the primary part of the map to the “Floor”.
## Adding The Map
To add whatever map into the song you want you first find the song you want in SongIDs (ReplicatedStorage > SongIDs). Once you find the song you want to add the map to, you only need to add this:
```lua
['Tutorial'] = {
	Instrumental = 0;
	Voices = 0;
	mapProps = "name of the map"; -- This is what you add
}
```