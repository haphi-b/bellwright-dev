# Bellwright Dev
Just some tools and resources around doing fan development around Bellwright

## Icons
Right now its only icons I extracted for another project and thought it would be nice to make these assets public.

You'll find the icons that I extracted from Bellwright Modkit in **bellwright-icons.zip**. Here is also a python script `uasset_source.py` that I created with claude. I enables you to extract the icons from uasset-files that are found in Modkit subdirectories so that you don't need to open modkit. 

Example:
`python uasset_source.py C:\Program Files\Epic Games\BellwrightModkit\Game\Content\Mist\UI\Icons out`

More documentation in the script itself. You will need to install python >= 3.14 and run `pip install pillow numpy`.

## Expose more
Use members of the game's code in your Blueprint mod that the Modkit normally hides, for example a village's
production facilities. A searchable list of all members, a small Python script that unlocks the ones you pick in
your Modkit (the game and your players need nothing), and a guide that also shows how a free chat AI can help you
find your way. See [expose-more](expose-more/README.md).

## Bird's Eye Base
A free camera from above to copy into your own Blueprint mod: camera, keys, key bar and the loading of the land are
done, your mod starts and ends the view. How to get it, a complete example with one key, and all calls, events and
settings: see [BIRDS-EYE-BASE.md](BIRDS-EYE-BASE.md).
