<br />

# Support requirements

There are two basic requirements for compatibility: your camera needs to have a manual shutter input, and be compatible with the gPhoto project. If you pass those tests you should be good.

These models of camera have all been tested by contributors to the project:

## Canon
| Model | Tested OK? | Notes |
|:---:|:---:|:---|
| 6D | Yes||
| 60D | Yes ||
| 600D | Yes||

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
|1| Is the intvlm8r able to wake the camera and fire a shot on schedule? (If your camera has a manual shutter input, problems here might be wiring and not 'compatibility' per se. Check the build docs for more details)||
|2| Does "Wake the camera" wake it?||
|3| Having woken the camera, does the home page correctly report Camera, Lens, images, available shots & battery?||
|4| Assuming the camera's not in .raw mode (and there's at least one photo on its memory card), is the last image visible on the home page?||
|5| Does the Thumbmails page display thumbs?||
|6| Does the Camera Settings page correctly populate all of the fields shown?||
|7| Does Preview trigger the camera to take a photo, which then displays? (But don't expect .raw to work)||
|8| Can you Apply changes that stick when the page reloads?||
|9| On the Transfer Settings page, can you click Copy Now, and then after some time (depending on how many images are on the camera) the count is correct on the Home page?||

<br />

A failure of any of these tests isn't necessarily the kiss of death for your camera. It might be something we can tweak in the code.

<br />
 