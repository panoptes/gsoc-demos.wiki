Live at [Detecting Exoplanets](https://projectpanoptes.org/gsoc-demos/detecting_exoplanets.html)

### Related files:
#### HTML:
* ```/detecting_exoplanets.html ```
#### CSS and Assets:
* ```/styles/common.css ``` **warning !** _common file to multiple pages_ 
* ```/styles/detections.css ```
* ```/assets/logo-white.png```
#### JavaScript:
* ```/scripts/initialize.js ``` **warning !** _common file to multiple pages_
* ```/scripts/detecting_exoplanets.js ```
#### Frameworks & Libraries linked via CDN:
* Bootstrap 4.3.1 (CSS ans JS)
* JQuery 3.4.1 
* Popper.js 1.14.7 - required by some components of bootstrap 4.
* Fontawesome free 5.8.2 - for social icons and play/pause buttons
* noUiSlider 13.1.5 (CSS and JS) - for sliders

### Description:
The "Detecting Exoplanets" page is designed to give a brief idea about the transit method to detect exoplanets. It consists of two HTML5 Canvas'. On one canvas the animation of the _star-exoplanet_ system is shown and on the other canvas, the _transit light curve_ corresponding to the system being animated is displayed.

A point is animated on the Transit Light Curve as the exoplanet revolves around its star, displaying the relative brightness perceived by an observer on Earth.

### Component-wise analysis: 
### JS Components:
* ```updateAnimationParameters(r_star = starRadius, relative_planet = planetRelativeRadius, orbital_radius = orbitalRadius, inclination_angle = inclination)```<br>
This function updates the global parameters of the star system and also sets the update flag to signal to the drawSystemAndCurve() function to update the transit curve on the canvas.
* ```createSlider(slider, start, min, max, sliderLabelId) ```<br>
This function calls the noUiSlider.create() function with the minimum,maximum and start values specified as *min*,*max* and *start* input parameters. The *slider* parameter is the element returned by document.getElementById() that has to behave as the slider and the sliderLabelId is the id of the slider label element.
* ```updateSlider(slider, min, max) ```<br>
This function calls the slider.noUiSlider.updateOptions() function to update the minimum and maximum values of the slider as specified by *min* and *max* input parameters. It is always ensured that the maximum is atleast one unit larger than minimum. If after changing the minimum and maximum, the current value of the slider is NaN, it is set to the minimum value otherwise it is set to the maximum of the current and the minimum value.
* ```dimensionsFromString(str) ```<br>
This is a helper function that takes a string of the form "326.47px" and returns a number 326.47 . This is used for JQuery methods that return string values for dimensions of DOM elements.
* ```customRequestFullScreen() ```<br>
Includes a browser shim that makes the requestFullScreen() call uniform across browsers and calls requestFullScreen on the *animationContainer* which is the parent of the two canvas elements. It also locks the screen orientation in landscape mode and calls toggleFullScreen().
* ```toggleFullScreen()```<br>
This function adds the fullscreen class to the animationContainer as well as its children. 
* ```hideControls()```<br>
* ```customExitFullScreen()```<br>
* ```onFullScreenChange()```<br>
* ```generateRandomStarField() ```<br>
* ```drawStarField(ctx,width,height,zoom,starfield)```<br>
* ```drawSemiOrbit(ctx, cx, cy, radius, inclination, direction)```<br>
* ```drawStar(ctx, cx, cy, radius)```<br>
* ```drawPlanet(ctx, cx, cy, angularPosition, radius, orbitalRadius)```<br>
* ```zoomSequence()```<br>
* ```drawStarSystem(starRadius, orbitalRadius, inclination, angularPosition,zoom = 1)```<br>
* ```calcTransitParameters(r_star, r_planet, orbitalRadius, inclination)```<br>
* ```drawTransitCurve(canvasId, transitParameters)```<br>
* ```resizeCanvas(canvasId)```<br>
* ```mapToCanvas(canvasXRange, canvasYRange, dataAxisXMin, dataAxisYMin, dataPointX, dataPointY, dataAxisXMax, dataAxisYMax)```<br>
* ```drawSystemAndCurve()```<br>
* ```play()```<br>
* ```pause()```<br>
* ```cacheSystemParameters()```<br>
* ```resetSystemParameters()```<br>
* ```setKioskMode()```<br>
* ```setAnimationMode()```<br>
* ```setSandboxMode()```<br>
* ```nextSequence()``` <br>
