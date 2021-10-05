<br />

# Support requirements

There are three basic requirements for compatibility: your camera needs to have a “cable release” socket (that doesn't use the camera’s USB port), be able to be powered by an external power source either via a power socket or a dummy battery and be able to be remote controlled by gphoto via USB. (See [http://www.gphoto.org/proj/libgphoto2/support.php](http://www.gphoto.org/proj/libgphoto2/support.php).) If you pass those tests you should be good.

These models of camera have all been tested by contributors to the project:

## Canon
| Model | Tested OK? | Notes |
|:---:|:---:|:---|
| 250D | Partial | Requires Raspbian 'bullseye' & libgphoto 2.25.27 or later for full support|
| 40D | Yes||
| R5 | Partial\* | Requires Raspbian 'bullseye' & libgphoto 2.25.27 or later for full support|
| 550D | Yes||
| R6 | Partial\* | Requires Raspbian 'bullseye' & libgphoto 2.25.27 or later for full support|
| 6D | Yes| WiFi needs to be Disabled|
| 60D | Yes ||
| 600D | Yes||
| 7D | Yes||
| 700D | Yes||
| 90D | Partial\* | Requires Raspbian 'bullseye' & libgphoto 2.25.27 or later for full support|

\* Untested. Theoretically partially supported as generic PTP cameras pending full support in libgphoto.

## Nikon

Software support for Nikon cameras is coming in release 4.1.0, ETA early June 2021.

If your camera has a separate connector for remote control and USB, and the common (sleeve) of the 2.5mm plug is negative with respect to the tip and/or ring, we expect it will be supported. To confirm this, hold the negative (black) probe of a digital multimeter/voltmeter on the sleeve - the conductor furthest away from the tip - and touch the positive (red) probe on either the tip or the middle conductor (the 'ring'). If the voltmeter reads a positive voltage (typically in the 2-3V range) you're good!

| Model | Tested OK? | Notes |
|:---:|:---:|:---|
| D700 | Yes||
| D3300 | Yes ||
| D5200 | TBC |Testing underway (as at 13 May 2021)|

## Sony
| Model | Tested OK? | Notes |
|:---:|:---:|:---|
|a6500|No| No remote trigger input. (It relies on the USB port for all remote control)|

<br />

# Test Schedule

Want to give your camera a comprehensive test? Take it through this table of tests.

## (More to come)

| Step | Action | Success? | Notes |
|:---:|:---|:---|:---|
|1| Is the intvlm8r able to wake the camera and fire a shot on schedule? (If your camera has a manual shutter input, problems here might be wiring and not 'compatibility' per se. [Check the build docs](https://github.com/greiginsydney/Intervalometerator/blob/master/docs/step4-pcb-assembly.md#adding-the-components) for more details)||
|2| Does "Wake the camera" wake it?||
|3| Having woken the camera, does the home page correctly report the image count, available shots & battery?||
|4| Assuming the camera's not in .raw mode (and there's at least one photo on its memory card), is the last image shown on the home page?||
|5| Does the Thumbnails page display thumbs?||
|6| Does the Camera Settings page correctly populate all of the fields shown?||
|7| If you adjust settings on the camera and refresh the page, are they all detected and shown correctly?||
|8| Does Preview trigger the camera to take a photo, which then displays? (NB: it won't allow you to Preview if .raw is selected)||
|9| Can you Apply changes that stick when the page reloads?||
|10| On the Transfer Settings page, can you click Copy Now, and then after some time (depending on how many images are on the camera) the count is correct on the Home page?||

<br />

Before using any camera, it's recommended that you update the camera's firmware to the latest version. Some older firmware versions are known to have problems with gphoto2.

A failure of any of these tests isn't necessarily the kiss of death for your camera. It might be something we can tweak in the code.

 