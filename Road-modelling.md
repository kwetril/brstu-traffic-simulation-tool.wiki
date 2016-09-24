# Road Modelling

We will use 3rd order Bézier curves to represent roads. This should allow tuning curve ends and make transitions between lines smooth.  

![Bézier path example](http://3d-orange.com.ua/wp-content/uploads/2011/06/curves_15.png)

Drawing can be done with `GeneralPath.curveTo()` method.

Position on the curve is represented with parameter `t` from which coordinates can be calculated. When vehicle moves along the curve we need to find point at given distance from the current point. To do that [De Casteljau's algorithm](https://en.wikipedia.org/wiki/De_Casteljau%27s_algorithm) may be used.

Useful links:  
- [Tracing a curve at fixed distance intervals](http://pomax.github.io/bezierinfo/#tracing)