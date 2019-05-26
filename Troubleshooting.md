# Troubleshooting

<hr/>

## Browser Errors

A browser error will show when the Pi is unable to present a web-page. 

### 500 - Internal Server Error

There's something wrong, most likely in intvlm8r.py.

SSH or SCP to the Pi and check out the error log at `/home/pi/www/gunicorn.error`.

### 502 - Bad Gateway

In a working (established) system, this indicates the Pi is too busy to present a web-page. You're most likely to encounter this for the first minute or two after the Pi starts, as it's copying images from the camera. It's also commonplace to receive this if you clicked "Transfer Now" from the Transfer Settings page and there were a lot of images to copy across. Wait a little while and refresh the page in your browser.

If you're seeing this as a result of a build step, or you're working on the code, it's usually a bug. SSH or SCP to the Pi and check out the error log at `/home/pi/www/gunicorn.error`.

### 504 - Gateway Time-out

The Pi's probably still booting. Wait a little while and refresh the page in your browser.

<hr/>

## Application Errors 

Application Errors are the messages that display in a red banner in the intvlm8r's web-page.

### Unknown Model / No or unknown camera detected
There are many reasons why the app might report "Unknown Model", or "No or unknown camera detected".

If you receive this error after having attempted to wake the camera, the first thing to check is if the camera is indeed awake, as the process has two steps: wake the camera via the remote cable, then talk to it using gphoto2 over USB.

- #### If it's not awake
    This indicates there's an issue with the remote control interfacing.
    - Are the J3 and J4 jumpers set correctly, and not fallen off?
    - The connectors at both ends of the remote control cable seated firmly?
    - (The camera's power is OK?? Make sure you can wake it by half-pressing the shutter button. Sorry, had to ask.)
- #### If it's awake
    Something's awry with the USB.
    - The camera might be connected to the wrong USB port on a Pi Zero. (Check the component overlay in the [docs](https://github.com/greiginsydney/Intervalometerator/tree/master/docs) folder.)
    - It's an unknown camera (not compatible with the intvlm8r).
    - It's worth checking it's not an issue with the intvlm8r's code. For this you can ssh to the Pi and run some of the python gphoto scripts that are installed by default. Try this:
    ```python
    cd /usr/local/share/python-gphoto2/examples
    sudo python camera-summary.py 
    ```
       If this responds with information about your camera, there's an issue in the intvlm8r, so focus your debugging on `/home/pi/www/intvlm8y.p`. If it fails, there's a deeper underlying USB issue. See "USB errors" below.

### Could not claim the USB device
Another thread (or user) is currently accessing the camera. This may just be a background process copying images from the camera to the Pi. This will normally be a transient error.

### No storage info available
This message displays if the camera reports a missing or faulty memory card. 

<hr/>

## Camera Errors

### Dead memory card - 0 images on camera

This screen-grab of the intvlm8r helped us diagnose a dead memory card.

<p align="center">
<img src="https://user-images.githubusercontent.com/11004787/57963739-58843900-796c-11e9-90ac-8e69e1531ec0.png" width="50%">
</p>

The System Date and Next/Last Shots all report that the intvlm8r is attempting to fire off photos. That we can see the camera is a 600D means (1) it's connected, (2) it's awake, and (3) that the USB port is working between it and the Pi.

Had the camera reported it had 'nn' images and a datestamp for the last one we would have suspected the remote control cable had become dislodged, but the lack of this info suggested otherwise.

Manual intervention at this stage was required, and an in-person check of the camera reported it saying "No card in camera". A test for this issue was added to intvlm8r.py, and it now reports "No storage info available" to the web-page.

<hr/>

## USB Errors
If there are problems with USB communication between the Pi and the camera lots of things will stop working, but the Intervalometerator's been designed so that the camera is still able to take photos if the Pi or USB go faulty.

USB errors will usually manifest themselves as the total failure to communicate with the camera, beyond being able to wake it and fire scheduled photos. The browser will report "Unknown Model" and/or "No or unknown camera detected".

### Test steps
- Before proceeding here, confirm first this isn't a different problem. See the test steps in [Unknown Model / No or unknown camera detected](https://github.com/greiginsydney/Intervalometerator/wiki/Troubleshooting#unknown-model--no-or-unknown-camera-detected).
- Assuming the web-site's responding we know the Pi's running, which confirms it's powered and that it's "sane" - the OS, file system and application all appear to be sufficiently intact.
- Back so soon? Damn. Try re-seating the USB connectors at both ends. Be careful with the micro USB connector on the Pi Zero as these are relatively fragile.
- Is the USB cable OK? Check carefully to ensure it's not been accidentally damaged by being pinched in the box's seal when it was closed?
- Are you using the right USB port on the Pi Zero? It's labelled on the white PCB overlay, but you need to be using the USB socket closest to the HDMI socket. The other USB socket is only a power input - it's useless for communicating over.
- Is there any sign of physical damage to the USB socket? It's not sitting at an angle: left or right, pointing up or down? It's only a surface-mounting socket, so it could have been damaged if the cable was pulled.
- If you happen to have another *supported* camera handy, move the USB connector to it, wake it, then see if everything comes good. If it does, the problem is with the original camera. 
- If you happen to have a keyboard or mouse, plug it into the socket. If the socket and board are good. <TODO>
<hr/>

