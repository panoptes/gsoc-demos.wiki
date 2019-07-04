Live at [Introduction to exoplanets](https://projectpanoptes.org/gsoc-demos/exoplanets.html)

### Related files:
#### HTML:
* ```/exoplanets.html ```
#### CSS and Assets:
* ```/styles/common.css ``` **warning !** _common file to multiple pages_ 
* ```/styles/intros.css ```
* ```/assets```
#### JavaScript:
* ```/scripts/initialize.js ``` **warning !** _common file to multiple pages_
* ```/scripts/animations.js ```
* ```/scripts/hermite.js ```**Library** [view source](https://github.com/viliusle/Hermite-resize)
#### Frameworks & Libraries linked via CDN:
* Bootstrap 4.3.1 (CSS ans JS)
* JQuery 3.4.1 
* Popper.js 1.14.7 - required by some components of bootstrap 4.
* Fontawesome free 5.8.2 - for social icons and play/pause buttons

### Description:
The "Introduction to Exoplanets" page is designed to give a brief idea about what exoplanets are. It consists of a HTML5 Canvas on which images are drawn as frames giving the appearance of a animated video/slideshow. The subtitles provide information about the image being displayed. The canvas is designed to resize gracefully without affecting the quality of the next frame being drawn by using a third-party library called Hermite Resize (JavaScript).

As soon as all the frames are loaded, the _play_ button turns green. On click, it changes to a _pause_ button. Resume functionality is supported. On finish, the animation stops and can be restarted from the beginning by the _play_ button again.

### Page Components: 

### JS Functions:
* ```resampleAllCanvas()```
* ```fade()```
* ```textDraw(canvasId,canvasContext,canvasText,fontStyle="sans-serif")```
* ```nextImage()```
* ```play()```
* ```pause()```
* ```setAnimationSpeedFactor(speed)```
* ```customRequestFullScreen()```
* ```toggleFullScreen()```
* ```hideControls()``` not hoisted
* ```customExitFullScreen()```
* ```onFullScreenChange()``` not hoisted

