# Road Modelling

We will use 3rd order Bézier curves to represent roads. This should allow tuning curve ends and make transitions between lines smooth.  

![Bézier path example](http://3d-orange.com.ua/wp-content/uploads/2011/06/curves_15.png)

Drawing can be done with `GeneralPath.curveTo()` method.