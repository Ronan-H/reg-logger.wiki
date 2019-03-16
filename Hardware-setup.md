This page showcases the hardware setup for the project.

## Upstairs Raspberry Pi
<div align="center"><img src="images/upstairs-setup-cropped.jpg" width="500" /></div>

This Raspberry Pi is plugged directly to the router over ethernet, and has the Raspberry Pi camera module connected. This Pi runs the main part of code: estimating the speed/position of cars, signalling for an image from the DSLR camera to be captured, database management, etc. It runs the whole project, except for the role that the second Pi fulfills:

## Downstairs Raspberry Pi
<div align="center"><img src="images/downstairs-setup-cropped.jpg" width="500" /></div>

This Raspberry Pi is connected over USB to a Nikon DSLR camera, and communicates with the router over Wi-Fi. It's only responsibility is to take a picture exactly when the upstairs Raspberry Pi tells it to, and send that picture back. The DSLR camera was placed downstairs purely to get the best angle and shortest distance possible to passing cars, to capture a nice, sharp image of the registration plate.

## Accessing the Raspberry Pis
As is shown in the images above, neither of the two Raspberry Pis are set up as most computers (ie. with keyboard, mouse, monitor etc). Both Pis are accessed through SSH.
<div align="center"><img src="images/remote-access.png" width="800" /></div>
<div align="center"><i>Top Left: upstairs Pi SSH | Top Right: upstairs Pi SFTP | Bottom Left: downstairs Pi SSH</i></div>

In this way, the project JARs can be ran on both Pis, images can be retrieved, etc.