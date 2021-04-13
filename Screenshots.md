# Anti-aliasing

By default, D2DX applies FXAA to problematic edges (like sprites, walls and shadows). The goal is to get edges of objects to look similar to the "interior" AA present in the artwork.

## FXAA enabled (default)
<img src="https://github.com/bolrog/d2dx/blob/main/screenshots/d2dx_fxaa1.png" width="602px">

## FXAA disabled (-dxnoaa)
<img src="https://github.com/bolrog/d2dx/blob/main/screenshots/d2dx_nofxaa1.png" width="602px">


# General comparison

The following screenshots were taken with Diablo II LoD 1.13d.

To accurately compare the image quality, make sure to view the screenshots on at least a 1920x1080 display.

## D2DX 0.99.411 (default) 

- [Screenshot 1](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/d2dx1.png)
- [Screenshot 2](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/d2dx2.png)
- [Screenshot 3](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/d2dx3.png)

## D2DX 0.99.411 (-dxnowide)

- [Screenshot 1](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/d2dx_dxnowide1.png)
- [Screenshot 2](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/d2dx_dxnowide2.png)
- [Screenshot 3](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/d2dx_dxnowide3.png)

## Sven's Glide Wrapper (keepaspectratio, desktopresolution, 32-bit, supersampling, shader-gamma)

- [Screenshot 1](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/svens1.png)
- [Screenshot 2](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/svens2.png)
- [Screenshot 3](https://raw.githubusercontent.com/bolrog/d2dx/73239b9b5cd2017ea019515fa5248673cf2e8217/screenshots/svens3.png)

Note: I was unable to get the Windows 10 screenshot tool to work in fullscreen unless checking "desktopresolution", which softens the image more than if it was not selected.
