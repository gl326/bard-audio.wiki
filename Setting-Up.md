## Importing Bard Audio into your GameMaker Project
Visit the [Releases](https://github.com/gl326/bard-audio/releases) tab and download the provided .yymp file. Then, in GameMaker Studio 2, load up your project > click on "Tools" on the main toolbar > Select "Import Local Package" from the drop-down menu > then import everything from the Bard Audio local package.

## Hooking Stuff Up
There are a few key scripts you'll want to make use of to hook this system into the flow of your game. Check out the List of [System functions](https://github.com/gl326/bard-audio/wiki/Functions-Reference#System) here. There is an object called objAudio included in the project which implements all these functions to a very basic extent, but you might want to hook them up somewhere that makes sense for you.

Once you are set with that, you should try running your game and have it start in the new 'rmAudioEditor' room that's in your project. This room is the visual editor and will get you to provide your project location to it, then load in all your audio assets and be ready to start designing effects.

## How can I incorporate this into my existing project?
This can be imported into any GameMaker project. BUT, it is not written to be a simple translation from native GameMaker audio calls to this. Rather than working directly with audio assets, this engine mostly works with the audio _folders_ in your project as a way of constructing events out of multiple audio assets. And because it's designed to be used in collaboration with a sound designer, a lot of effects are expected to be designed using the visual editor, rather than defined in code. It will not break any existing functionality in your project, but keep in mind that this generally represents an alternative workflow from usual GameMaker.
