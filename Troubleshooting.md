# Troubleshooting

## Browser Errors

A browser error will show when the Pi is unable to present a web-page. 

### 500 - Internal Server Error

There's something wrong, most likely in intvlm8r.py. SSH or SCP to the Pi and check out the error log at /home/pi/www/gunicorn.error.

### 502 - Bad Gateway

In a working (established) system, this indicates the Pi is too busy to present a web-page. You're most likely to encounter this for the first minute or two after the Pi starts, as it's copying images from the camera.

If you're seeing this as a result of a build step, or you're working on the code, it's usually a bug. SSH or SCP to the Pi and check out the error log at /home/pi/www/gunicorn.error.


## Application Errors 

Application Errors are the messages that display in a red banner in the intvlm8r's web-page.

### Unknown Model
There are many reasons why the app might report Unknown Model:
* There is no camera connected, or it's connected to the wrong USB port on a Pi Zero. (Check the component overlay in the [docs](https://github.com/greiginsydney/Intervalometerator/tree/master/docs) folder.)
* The camera's asleep. If the "Wake the Camera" button can't rouse it, check the remote control cable is connected OK.
* It's an unknown camera (not compatible with the intvlm8r).
* Its battery's flat!

### Could not claim the USB device
Another thread (or user) is currently accessing the camera. This may just be a background process copying images from the camera to the Pi. This will normally be a transient error.
