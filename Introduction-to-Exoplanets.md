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
* ```resampleAllCanvas()```<br>
This function changes the canvas height and width attributes to the css height and width dimensions and resamples the canvas for the image to be rendered properly on the canvas. Modifies the main canvas(rendered) and its two clones(not rendered).
* ```fade()```<br>
This function draws the current frame to the *lastCanvas* and the next frame to the *nextCanvas* with a varying opacity such that the sum of their opacities equals one. The contents of both the canvas are drawn to the *mainCanvas* rapidly which gives the effect of fading from one frame to another on the whole.
* ```textDraw(canvasId,canvasContext,canvasText,fontStyle="sans-serif")```<br>
This function chooses the font size as a fraction of the canvas height attribute and draws the text to the canvas at the bottom and center aligned. It automatically splits the text into lines making use of the *context.measureText(text).width()* method of the canvas context. It also sets the timeout to next frame proportional to the length of the text to be drawn to the canvas. 
* ```nextImage()```<br>
This function calls the appropriate method based on whether the current frame is a string or an image. The subtitle text is treated as a different frame with only text for simplicity. If text is found, the drawText() function is called otherwise, the fade() function is called. If the value of the *current* variable that keeps track of the frames exceeds the number of frames it ends the animation.
* ```play()```<br>
Resamples the canvas before beginning the animation. Checks to see if the animation has been paused (using the *cachedCurrent* variable). If found, continues from the most recent frame. Otherwise starts from the beginning.
* ```pause()```<br>
Upon being called, this function sets the value of *current* to frames.length+1 so that the nextImage() function stops the animation. It also saves the value of the *current* variable before pausing to *cachedCurrent*
* ```setAnimationSpeedFactor(speed)```<br>
Sets the value of the *speedFactor* variable if input parameter *speed* is between 0.5 and 2. Otherwise doesn't change the *speedFactor* global variable but logs to the console.
* ```customRequestFullScreen()```<br>
Includes a browser shim that makes the requestFullScreen() call uniform across browsers and calls requestFullScreen on the *animationContainer* which is the parent of the *mainCanvas*
* ```toggleFullScreen()```<br>
Sets the fullscreen class on various components to change their appearance for fullscreen view. Also calls the *hideControls()* function to hide the animation controls on mouse-move or touch with a time-out specified in *hideControls()*
* ```hideControls()``` not hoisted <br>
When called, resets timer if already started and hides *animationControls* if one second has elapsed since the last call.
* ```customExitFullScreen()``` <br>
When called, removes the *fullscreen* class from the elements in fullscreen view, unlocks the screen orientation and changes the *animationControls* display back to inline-flex and removes event listeners added to hide *animationControls*
