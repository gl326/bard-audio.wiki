A class_audio_tween is a generally useful tween class which can change the named variable of _any_ struct or class over time. 

## `tween_audio(variable_string_name,dest,timeInSeconds=1,curve=1,isColor=false)`
This creates a new tween and returns a pointer to the tween struct which you can use to add additional functions or change its internal variables. This is scoped to the calling object, so as long as the calling instance has access to a variable with the name you provided, it will work. 

### About "curve":
Curve describes how the value animates from its starting point to its destination. By default, you can leave "curve" as 1 to create a linear animation, which works perfectly fine 90% of the time, especially if you are tweening an audio state like volume. 

If you set curve  to any value 0 - 10 it will apply a power function to the change (ie. a curve of 1 is linear, whereas a curve of 3 will start changing slowly and then rush to the final volume, and a curve of 0.5 will move quickly at first and then settle at the destination). In place of a number, you can also supply an easing script. A handful of easing scripts are included in Scripts > general > easing with the rest of these resources. The most common one I use is QuadInOut, which has a very smooth in/out animation.