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

* ``` function mapToCanvas(canvasXRange, canvasYRange, dataAxisXMin, dataAxisYMin, dataPointX, dataPointY, dataAxisXMax, dataAxisYMax) ```

* ``` drawSemiOrbit = function (ctx, cx, cy, radius, inclination, direction)```

* ``` drawStar = function (ctx, cx, cy, radius)```

* ``` drawPlanet = function (ctx, cx, cy, angularPosition, radius, orbitalRadius, inclination)```

* ``` drawStarSystem = function (ctx,starRadius,planetRelativeRadius, orbitalRadius, inclination, angularPosition,zoom = 1)```

* ``` calcTransitParameters = function (r_star, r_planet, orbitalRadius, inclination)```

* ```drawTransitCurve = function (canvasId, transitParameters)```

* ```function dimensionsFromString(str)```

* ```function starParametersObject(r_star,r_planet,orbital_radius,inclination_angle)```

* ```renderButton = function(elementId)```

* ```renderTransitCurveAndSystems= function ()```

* ```optionOnClick = function(option,element)```

* ```renderQuestion = function()```

* ```begin = function()```

* ```next = function()```

* ```previous = function()```
