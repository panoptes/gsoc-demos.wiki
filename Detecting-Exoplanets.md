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
* ```createSlider(slider, start, min, max, sliderLabelId) ```<br>
* ```updateSlider(slider, min, max) ```<br>
* ```dimensionsFromString(str) ```<br>
* ```customRequestFullScreen() ```<br>
* ```toggleFullScreen()```<br>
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
