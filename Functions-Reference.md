## System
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