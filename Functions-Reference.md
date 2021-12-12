1. [System](https://github.com/gl326/bard-audio/wiki/Functions-Reference#system)
> * [bard_audio_update()](https://github.com/gl326/bard-audio/wiki/Functions-Reference#bard_audio_update)
> * [bard_audio_clear()](https://github.com/gl326/bard-audio/wiki/Functions-Reference#bard_audio_clear)
> * [bard_audio_listener_update(_x,_y,_z = 0,_view_zoom_scale=1)](https://github.com/gl326/bard-audio/wiki/Functions-Reference#bard_audio_listener_update_x_y_z--0_view_zoom_scale1)
> * [bard_audio_debug_gui()](https://github.com/gl326/bard-audio/wiki/Functions-Reference#bard_audio_debug_gui)
2. [Music/Ambience State](https://github.com/gl326/bard-audio/wiki/Functions-Reference#musicambience-state)
3. [Music Events](https://github.com/gl326/bard-audio/wiki/Functions-Reference#music-events)
4. [Containers](https://github.com/gl326/bard-audio/wiki/Functions-Reference#containers)
5. [Parameters](https://github.com/gl326/bard-audio/wiki/Functions-Reference#parameters)
6. [Busses](https://github.com/gl326/bard-audio/wiki/Functions-Reference#busses)

# System
These functions are the absolute basic standard ones that would be used in any project to hook the system into the flow of your game.

## bard_audio_update()
This should generally be run _once per frame_, i.e. in the Step event of a global controller object or something like that. This is where the state of all your audio will update. Internally, all timing and updates are based on the actual play states of the sound files and on deltatime / milliseconds, not frames.

## bard_audio_clear(clearPersistent = false)
This should generally be run in a Room End event or equivalent "Level End" event in your game. This cleans up audio players, ends their associated sounds, and frees up the associated memory. Audio that is marked "persistent" like music or background ambience will continue to play unless you explicitly set the clearPersistent flag to TRUE ie. with **bard_audio_clear(true);**

## bard_audio_listener_update(_x,_y,_z = 0,_view_zoom_scale=1)
This updates the position of the audio listener to the specified x,y,(z) location. "Where" audio seems to be coming from will based on the spatial relationship between this "listener" position and the 3D position of playing sounds. Generally speaking, you'll want to run this function every frame and simply place the listener at the center of the camera view.

In the script **bard_audio_system** you'll find a global variable definition for **global.listener_distance** among other values - this is the default distance the listener is positioned away from the screen. The further it is, the less sounds will appear to pan left and right of the listener. Audio sounds most natural when the listener position reflects where the actual player's head is relative to the game screen. The _view_zoom_scale input scales this distance, such that if your game camera is zoomed in (thus scaling the view by some amount less than 1), the listener will be placed closer to the screen, making audio sound louder and closer. Or if the view is zoomed out (thus scaling the view by some amount greater than 1), the listener will be farther and audio will be quieter and more distant.

## bard_audio_debug_gui()
Run this in a Draw GUI event to display information on the state of the audio system including currently playing sounds, their input volumes, emitter positions, beat timing, etc.

# Music/Ambience State
These functions are for playing, getting data from, and updating global audio state and sounds, ie. music and ambiences. You do not need to use these if you would rather have your music and ambience state controlled your own way. They are essentially just interfaces for **class_audio_playstack()** instances called **global.music_system** and **global.ambience_system**. For the audio assets themselves you will need to provide string names of containers which you previously defined in the Audio Editor.

## music_set(_container_name, tier=0, fadeOutTime=2, playbackGap=0, leaveOldPaused=false)
This sets the currently playing background music to the specified container. The "tier" can be any integer value 0 or greater (generally 0 - 3). In place of the container name, you can say **0** to mean "silent" or **-1** to mean "empty/no instruction." 

By assigning music a higher "tier," it will remember music playing on a lower tier and be able to return to it later. For example, if you are exploring an overworld area with its own background music on tier 0, you could enter combat and begin playing battle music on tier 1. Then when combat is over, set the tier 1 music to -1, thus allowing the overworld music to resume. If you want to enter a cutscene that is temporarily silent, you could set the tier 1 music to 0, and then -1 when you want the regular music to resume. Playing a non-looping container on a higher tier will also automatically resume the lower-tier music when the higher-tier song ends, like if you want to play a short jingle for finding an item.

## set_music_key(key_name)
This lets you set the current musical key to one you defined in the **bard_audio_system_music_keys** script. The current music key only really matters if you use **container_play_note()**.

## music_playing()
Return the string name of the container that is currently playing from the music system. It will return 0 if it is currently set to be silent, or -1 if there is no instruction found.

## music_playing_tier()
Returns the "tier" of the currently playing music audio. (An integer).

## music_pause()
Pauses the currently playing music and prevents any updates until unpaused.

## music_unpause()
Unpauses the music system.

## music_time()
Return the current playtime of the current music container, in seconds.

## music_time_beat()
Return the current playtime of the current music container, in beats. Beats are measured based on the "starting beat" and BPM you set for the music in the Audio Editor, or is set to 120BPM if none was provided. This counts progress through the song in terms of beats, so if you are halfway through the 1st beat of the song, this will return 0.5.

## music_bpm()
Returns the BPM of the currently playing song. This also factors in the current pitch setting on the music, so if it is slowed down or sped up then you'll see what the BPM effectively currently is.

## music_set_time()
This sets the playtime of the currently playing music to the provided time in seconds. This simply sets the playtime on the audio asset itself, so if you are playing a looping song that had a head intro, this won't revert the song back into its head.

## music_align()
This goes through all the audio layers in the currently playing song and sets them all to be at the same play position if they are sufficiently out of sync. This is a hack to correct music layers which can drift out of sync after a very long time. At one point Game Maker implemented audio_sync_groups to correct issues with this, but sync_groups have had their own issues int he past so by default we don't make use of them. If you are experiencing audio drift, you can try running this function every few minutes to correct it.

## ambience_set(_container_name,_tier=0,fadeOutTime=4)
This works just like [music_set()](https://github.com/gl326/bard-audio/wiki/Functions-Reference/_edit#music_set_container_name-tier0-fadeouttime2-playbackgap0-leaveoldpausedfalse) but for ambience instead. There are fewer interfaces for getting ambience data since you generally don't do a lot of effects with ambience. 

# Music Events
These scripts are all named tersely and differently from everything else because it felt cool (sorry). They all grab data off the current highest tier music in the **global.music_system**, so they rely on you playing audio through the above systems to function. If you understand the inner workings well enough you can recreate them easily enough on your own system though.

## beatEvent()
Return TRUE or FALSE if the currently playing music hit a new beat on the current frame. This state updates each time you run bard_audio_update(), and on a new beat will be TRUE for exactly 1 cycle and will then reset to false the next time bard_audio_update() is run. The frequency of beatEvents updates correctly if you change the pitch of the audio.

## doubleBeatEvent()
Like above, but will return TRUE on half-beats as well as on the beats themselves.

## measureEvent()
Like above, but will return TRUE only if the new beat also started off a new measure. Measures are counted based on how many beats per measure you set for he playing container in the Audio Editor. A typical 4/4 song will have a new "measure event" every 4 beats, whereas a 3/4 walts would be on every 3 beats, a 6/4 punk jam would be on every 6 beats, etc...

## beatMS()
This returns the length of 1 beat in milliseconds. It can be used to time visual effects; for example, **`draw_circle(x,y,10+(5 * sin(pi * current_time/beatMS())),true)`** would draw a circle that expands and retracts in time with the current background music.

# Containers
These functions are for playing and managing containers which you've defined in the Audio Editor.
## container_play( containerName)