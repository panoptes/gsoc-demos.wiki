Live at [test your understanding](https://projectpanoptes.org/gsoc-demos/test_understanding.html)
### Related files:
#### HTML:
* ```/detecting_exoplanets.html ```
#### CSS and Assets:
* ```/styles/common.css ``` **warning !** _common file to multiple pages_ 
* ```/styles/test_understanding.css ```
* ```/assets/logo-white.png```
#### JavaScript:
* ```/scripts/initialize.js ``` **warning !** _common file to multiple pages_
* ```/scripts/testing.js ```
#### Frameworks & Libraries linked via CDN:
* Bootstrap 4.3.1 (CSS ans JS)
* JQuery 3.4.1 
* Popper.js 1.14.7 - required by some components of bootstrap 4.
* Fontawesome free 5.8.2 - for social icons and play/pause buttons

### Description:
The "Test your Understanding" page is designed to test the core concepts of the user in connection to the transit method for detecting exoplanets. It consists of one main HTML canvas on which the transit curve is rendered and four other canvas elements on which the star systems corresponding to the options are displayed. Only one of the options is the right answer.

Upon clicking the options, a pop up shows whether the option chosen is right or wrong. In case it is wrong, it provides a hint towards the right answer.

### Component-wise analysis: 
### JS Components:

* ``` resizeCanvas(canvasId)```
Resize canvas rendering grid to css canvas dimensions. <br>
__returns__: [height, width];
* ``` mapToCanvas(canvasXRange, canvasYRange, dataAxisXMin, dataAxisYMin, dataPointX, dataPointY, dataAxisXMax, dataAxisYMax) ```
Maps data range from data value points to canvas grid coordinates.<br>
__returns__: [canvasPointX, canvasPointY];
* ``` drawSemiOrbit = function (ctx, cx, cy, radius, inclination, direction)```
Draws a semi-elliptical orbit to the canvas context ctx with center specified by (cx,cy) and radius:radius. Inclination of the orbit is with respect to the observer on Earth. Direction specifies which half of the orbit to draw. The upper half or the lower half.
_ctx_ : canvas context object<br>
_cx_,_cy_: coordinates (numeric values)<br>
_radius_ : (numeric)<br>
_inclination_: in degrees (numeric)<br>
_direction_: either 0 or 1<br>
__returns__:  undefined
* ``` drawStar = function (ctx, cx, cy, radius)```
Draws a star to the canvas context _ctx_ at the point with coordinates (_cx_,_cy_) and radius _radius_
__returns__:  undefined
* ``` drawPlanet = function (ctx, cx, cy, angularPosition, radius, orbitalRadius, inclination)```
Draws a planet to the canvas context _ctx_ at the point on the orbit specified by _angularPosition_ where (_cx_,_cy_) is the orbital center and _radius_ is the planet radius and _orbitalRadius_ is the radius of the orbit and _inclination_ is the inclination of the orbit as seen from the Earth.
_ctx_ : canvas context object
_cx_,_cy_: coordinates (numeric values)
_angularPosition_ : in degrees (numeric value)
_radius_ : (numeric value)
_orbitalRadius_ : (numeric value)
_inclination_ : in degrees (numeric value)
__returns__:  undefined
* ``` drawStarSystem(ctx,starRadius,planetRelativeRadius, orbitalRadius, inclination, angularPosition,zoom = 1)```
_ctx_ : canvas context object
_starRadius_ : radius of the star in the star system (positive numeric value)
_planetRelativeRadius_ : relative radius of the planet w.r.t to the star's (value between 0 and 1)
_orbitalRadius_ : the radius of the orbit of the planet (numeric value)
_inclination_ : the inclination of the planet with respect to the Earth in degrees. (numeric value)
_angularPosition_ : the position of the planet on the orbit. (numeric value)
_zoom_ : the zoom level of the star system. Default is 1. (numeric value)
__returns__:  undefined
* ``` calcTransitParameters = function (r_star, r_planet, orbitalRadius, inclination)```
__returns__:  undefined
* ```drawTransitCurve = function (canvasId, transitParameters)```
__returns__:  undefined
* ```function dimensionsFromString(str)```

* ```function starParametersObject(r_star,r_planet,orbital_radius,inclination_angle)```

* ```renderButton = function(elementId)```
__returns__:  undefined
* ```renderTransitCurveAndSystems= function ()```
__returns__:  undefined
* ```optionOnClick = function(option,element)```
__returns__:  undefined
* ```renderQuestion = function()```
__returns__:  undefined
* ```begin = function()```
__returns__:  undefined
* ```next = function()```
__returns__:  undefined
* ```previous = function()```
__returns__:  undefined