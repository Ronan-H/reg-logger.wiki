One of the challenges with the project is that there's a delay between sending a signal to the DSLR camera using libgphoto2. In fact, there are several sources of latency when you want to capture an image from the camera:

* Several small sources of latency on the Raspberry Pi that tracks car movement (it takes time to decode a frame, process it, etc)
  * In other words, by the time you've processed a single frame, the car is no longer actually where it is in the frame
* Network latency over the LAN, sending the capture wait time to the other Raspberry Pi
* Latency in using libgphoto2 to tell the camera to capture an image
* Time for the camera to respond to this, including possibly preparing for the capture (adjusting things etc), and the shutter to close

Most of these delays are minor. However, somewhere in the last two in that list, is a 500-600 millisecond delay. This is why we can't just wait for the passing car to reach the point it needs to be to capture the registration plate and then capture an image, since it'll be ~500 milliseconds down the road, out of frame.

Worse than that, with the wrong setup, the latency in capturing an image can be variable, which completely throws everything off.

Today on April 10th, I managed to at least make the latency consistent. I think the main problem was that in the DSLRCamera class of the remote-capture project, the camera was being initialized every time an image was to be captured. Instead, I initialized the camera in the constructor. This seemed to help a lot.

I also compiled libgphoto2 myself instead of getting it through a package manager, meaning it's using a build from this year instead of 2016, which may have made a difference.

I also switched to the Nikon camera's "M" mode, where shutter speed and aperture can be fixed, which I think may prevent the camera from taking time to adjust these settings before capturing an image (although this is just a guess).

After making these changes, cars are now reliably in the same spot when the image is captured.

It may be possible to change how the remote-camera project uses libgphoto2 to drastically decrease the latency, with the right settings - the camera takes a photo immediately if I press the button on it. Or perhaps the Nikon camera I'm using isn't capable of reacting quickly to requests over USB, in which case trying a different DSLR camera may help.

Some threads discussing the delay in using libgphoto2 to capture images:
* https://github.com/gphoto/libgphoto2/issues/82
* https://sourceforge.net/p/gphoto/mailman/message/32703014/