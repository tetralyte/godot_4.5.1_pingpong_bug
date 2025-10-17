## 4.5.1 bug

When the Rotate animation is run inside the animation tree, its looping mode behaves like a linear repeat despite being set to ping-pong. 
When the Rotate animation is run via the animation player in the imported scene, the animation loops correctly as ping-pong.