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
* The main component of the page is the HTML5 ```canvas```. We use one canvas that is rendered to the DOM and two other canvas elements that are its clones to provide for image transition effects.
### JS Functions:
##### ```animations.js```
* ```resampleAllCanvas()```
This function changes the canvas height and width attributes to the css height and width dimensions and resamples the canvas for the image to be rendered properly on the canvas. Modifies the main canvas(rendered) and its two clones(not rendered).
* ```fade()```
This function draws the current frame to the *lastCanvas* and the next frame to the *nextCanvas* with a varying opacity such that the sum of their opacities equals one. The contents of both the canvas are drawn to the *mainCanvas* rapidly which gives the effect of fading from one frame to another on the whole.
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
