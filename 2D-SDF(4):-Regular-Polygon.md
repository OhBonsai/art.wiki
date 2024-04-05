- Shadertoy: [https://www.shadertoy.com/view/Mc3GWs](https://www.shadertoy.com/view/Mc3GWs)

- Geogebra:  [https://www.geogebra.org/classic/mcds6v9n](https://www.geogebra.org/classic/mcds6v9n)



Initially, I wanna to derive the SDF because I came arcoss the following code online, which i couldn't understand at all, but yet this code could magically draw a regular ploygon.

```glsl

float sdf_polygon(vec2 pt, float radius, int N) {

    float a = atan(pt.x, pt.y);

    float r =  PI * 2.0 / float(N);

    if (a < 0.) {

        a += PI * 2.0;

    }

    float d = length(pt) * (1. + f4 -  radius );

    float a2 = floor(f1 * .5 + a /r)*r;

    return cos(a2 - a) *d - f2 / 2.0;

}

```

Until now, I still don't understand this piece of code... .But through derivation, I've written a more elgant and understanable SDF function : ). 

The key to implementing a generic SDF for regular ploygons is using **Polar corrdinates** Polar coordinates are a two-dimensional coordinate system that specifies the position of a point on a plane based on the angle and the distance from a fixed central point known as the pole (often corresponding to the origin in Cartesian coordinates). Unlike Cartesian coordinates, which use a grid of vertical and horizontal lines to specify a point in space with x (horizontal) and y (vertical) coordinates, polar coordinates represent a point with the following two values:



1. **Radius (r):** The distance from the pole to the point. It is a non-negative value.

2. **Angle (θ):** The angle measured from a fixed direction (usually the positive x-axis in Cartesian coordinates), going anti-clockwise to the line segment that connects the point with the pole.




<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712292726145-bc695198-5d4f-4226-91c9-ff63aeed7fce.gif#averageHue=%23fdfdfd&clientId=uff100f81-68d5-4&from=drop&id=u76f0bded&originHeight=456&originWidth=720&originalType=binary&ratio=2&rotation=0&showTitle=false&size=1111234&status=done&style=none&taskId=u024ec55b-734c-40fe-920d-9313fc55492&title=" width="720"/>


Given a regular poloygon with N sides, centered at point $O(0, 0)$ with radius`r`，the circle can be divided into N pieces , Each pieces angle is $\delta$ . Any point $P(r1, \theta)$ can be allocated to one of these pieces based on $\theta$ . As illustrated, the starting angle of a circular segment is `2PI / N * 0`, and the ending angle is `2PI / N * 1`.  Assuming the starting point as $A$ , the ending point as $A^\prime$ . A perpendicular line from $O$ to $AA^\prime$ intersects at point $D$ .   SDF is the length of projection of $PO$ on $PD$ minus the length of  $PD$ . Hence we can write the following shader

```glsl

float sdf_polygon1(vec2 P, float radius, int sides) {

    float angle = atan(P.y, P.x);

    // Translate the value of angle into the range (0, 2 * PI).

    angle = P.y > 0. ? angle: angle + PI * 2.;

    

    float delta = 2. * PI / float(sides);

    float areaNumber = ceil(angle / delta);

    

    

    float theta1 = delta * areaNumber;

    float theta2 = delta * (areaNumber + 1.0);

   

    

    vec2 PA       = vec2(radius * cos(theta1), radius * sin(theta1) );

    vec2 PA_Prime = vec2(radius * cos(theta2), radius * sin(theta2) );

    vec2 PD       = (PA - PA_Prime)/2.0;

        

    float projectLength = abs(dot(PD, P)) / length(PD);

    return projectLength - length(PD) ;

}

```

In fact, we only need to know to lengths. one is the projection length of  $PO$ on $PD$ . antoher is the length of $PD$ .  The length of $PD$ can be directly calculated using $r \times cos(\delta / 2)$ .  The projection length can be determined by the angle betwwen $PO$ and . Then code can be simplified as follows

```glsl

float sdf_polygon3(vec2 P, float radius, int sides) {

    float angle = atan(P.y, P.x);

    float delta = 2. * PI / float(sides);

    float theta = mod(angle, delta) - delta / 2.0;

  

    float lengthPD         = radius * cos(delta / 2.0);

    float lengthProjection = length(P) * cos(theta)



    return lengthProjection - lengthPD;

}



```

Finally, we get the following graphic.


<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712292787856-db9f1bb5-7773-4c34-87d2-f9abf6253696.gif#averageHue=%23c4c4c4&clientId=uff100f81-68d5-4&from=drop&id=u73dc4c4c&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=522557&status=done&style=none&taskId=u5dedb709-2fab-4a4f-9e5f-30904b0c3d9&title=" width="720"/>
