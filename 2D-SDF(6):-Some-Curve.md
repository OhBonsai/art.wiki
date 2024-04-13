After understanding the concepts of vector angles, polar coordinates, symmetry, and the Signed Distance Function (SDF) of line segments, the fundamental approaches to common polygons are consistent. This section begins to derive shapes that are comprised of two circles of different sizes. 

- shadertoy: [https://www.shadertoy.com/view/4cGGWR](https://www.shadertoy.com/view/4cGGWR)

![b (1)](https://github.com/OhBonsai/art/assets/18596879/fc3d7858-e7af-4924-9538-5e422f8dd01a)

<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713011940475-32f161d5-db9e-498d-93df-e2b0c469a6f3.gif#averageHue=%23680c06&clientId=u022418d4-847f-4&from=paste&height=270&id=u18f87f52&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=1423390&status=done&style=none&taskId=ucf9c3225-2f7d-4661-b9b2-b1faefd7ea5&title=&width=480" width="720"/></kbd>

## Vesica

- geogebra: [https://www.geogebra.org/classic/xe2gcwzm](https://www.geogebra.org/classic/xe2gcwzm)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/jpeg/1780674/1712992394762-699479ec-e1c7-4bd2-8693-c11467958077.jpeg#averageHue=%23fdfdfd&clientId=uf1d991f3-f717-4&from=paste&height=539&id=u55303f77&originHeight=1078&originWidth=1600&originalType=binary&ratio=2&rotation=0&showTitle=false&size=107343&status=done&style=none&taskId=u7c3da06c-f92c-4c1f-b958-93c671513b1&title=&width=800" width="720"/></kbd>

Regarding the vesica shape, there are some complex derivations online, but I think you just need to judge the distance from point $P$ to point $B$ , and the distance from point $P$ to point $G$ .  I might have missed something, here is the code:
```glsl
float sd_vesica(vec2 P, float r, float d)
{
    P = abs(P);
    vec2 PB = vec2(-d, 0.0);
    float h = sqrt(r*r - d*d);
    vec2 PG = vec2(0.0, h);
    
    return min(
        distance(P, PB) - r,
        distance(P, PG)
    );
}
```


## Uneven Capsule

- geobebra: [https://www.geogebra.org/classic/vcxefvd7](https://www.geogebra.org/classic/vcxefvd7)
- shadertoy: [https://www.shadertoy.com/view/4cGGWR](https://www.shadertoy.com/view/4cGGWR)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/jpeg/1780674/1712585260314-3fd4c340-0e8b-459e-8462-8137612c59a4.jpeg#averageHue=%23fcfcfc&clientId=ued74101a-b327-4&from=drop&id=u78099f22&originHeight=1024&originWidth=1600&originalType=binary&ratio=2&rotation=0&showTitle=false&size=138448&status=done&style=none&taskId=ubfdd1996-48d5-408b-8961-c27418cee26&title=" width="720"/></kbd>


Given a circle c1 with the center at the origin and a radius of r1, and another circle c2 with the center at (0, h) and a radius of r2. The key is to find the blue vector v1 in the diagram, v2 is perpendicular to v1, and the angle $\theta$ of v1 is given by 
  $$\sin(\theta) = \frac{r1 - r2}{h}$$  
 Thus, the vector v1 is 
  $$(\sin(\theta), \cos(\theta))$$  
and the vector v2 is 
  $$(-\cos(\theta), \sin(\theta))$$  
 Depending on the magnitude of the projection k of the vector $\overrightarrow{OP}$ on v2, you can divide it into 3 regions. Eventually, you get the code:
```glsl
float sdf_uneven_capsule(vec2 p, float r1, float r2, float h) {
    p.x = abs(p.x);
    
    float sin_theta = (r1-r2) / h;
    float normalize_y = sin_theta * 1.0;
    float normalize_x = sqrt(1.0 - (normalize_y * normalize_y));
    float cos_theta = normalize_x;
    vec2 v2 = vec2(-normalize_y, normalize_x);
    vec2 v  = vec2(normalize_x, normalize_y);
    float k = dot(p, vec2(v2));
    
    // area1
    if( k < 0.0 ) return length(p) - r1;
    // area3
    if( k > cos_theta*h ) return length(p-vec2(0.0,h)) - r2;
    // area2
    return dot(p, v ) - r1;
}
```
## Egg

- geogebra: [https://www.geogebra.org/classic/ft8xzcpn](https://www.geogebra.org/classic/ft8xzcpn)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712997866742-5440dade-cd2e-4d4a-a83f-4ffa1560556d.gif#averageHue=%23fdfdfd&clientId=u022418d4-847f-4&from=paste&height=431&id=u7d1bf664&originHeight=862&originWidth=1280&originalType=binary&ratio=2&rotation=0&showTitle=false&size=649402&status=done&style=none&taskId=u221429fd-0ff3-42fe-ba6d-747e79bd973&title=&width=640" width="720"/></kbd>

To draw an egg shape as referenced in the illustration above, with point A's coordinates being $(d, 0)$ and a radius of $r$ . To solve for the SDF of an egg, it is primarily necessary to determine the three points $B$ , $D$ , and $O$ in the illustration as the centers of the circles. Decide whether to choose $B$ or $D$ based on the left and right side of the line $DF$ , and choose $B$ or $O$ based on the sign of the y-coordinate of point $P$ . Finally, the code is given:
```glsl

float sdf_mossegg(vec2 P, float r, float d ) 
{
    P.x = abs(P.x);
    
    vec2 B = vec2(-d, 0.);
    float hh = r-d;
    vec2 D = vec2(0, hh);
    
    
    if (P.y < 0.) {
        return length(P) - hh;
    } else {
    
        float t = cross2(P-B, D-B);
        if (t < 0.0) {
            float tt = sqrt(hh *hh + d * d);
            float rr =r - tt;
            return distance(P, D)  - rr ;
        } else {
            return distance(P, B) - d - hh;
        } 
    
    }
    
}
```
## Moon

- geogebra: [https://www.geogebra.org/classic/mq8phxnw](https://www.geogebra.org/classic/mq8phxnw)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713006814906-7fb2cfd5-05fc-49c6-88da-a2a13e92d2ad.gif#averageHue=%23fdfdfd&clientId=u022418d4-847f-4&from=paste&height=431&id=u03c0571a&originHeight=862&originWidth=1280&originalType=binary&ratio=2&rotation=0&showTitle=false&size=904919&status=done&style=none&taskId=u003915b6-aeca-43f1-bf4a-b9ed4c1900d&title=&width=640" width="720"/></kbd>

To draw a moon shape as referenced in the illustration above, with point B's coordinates being $(d, 0)$ and a radius of $r2$ . The central circle has a radius of $r1$ . The black bold part in the illustration depicts $d$ , $r1$ , and $r2$ . For the distance to the moon, it is divided into three regions, which involves calculating the distances from point $P$ to points $B$ , $C$ , and $D$ . Region determination is mainly carried out through vector cross product to judge the direction. The key is to calculate the coordinates of point $C$ . This problem can be translated into solving the equations of two circles:
The equations of the two circles are:

1. Circle A, center at $(0, 0)$ , radius $r_1$ : $x^2 + y^2 = r_1^2$ 
2. Circle B, center at $(d, 0)$ , radius $r_2$ : $(x - d)^2 + y^2 = r_2^2$ 

To solve these two equations, start by subtracting one from the other to eliminate $y^2$ , producing a relationship for $x$ :
  $$x^2 - (x - d)^2 = r_1^2 - r_2^2$$  
Expanding yields:
  $$x^2 - (x^2 - 2xd + d^2) = r_1^2 - r_2^2$$  
Simplify this to a linear equation for (x):
  $$2xd - d^2 = r_1^2 - r_2^2$$  
The valid (x) is thus:
  $$x = \frac{r_1^2 - r_2^2 + d^2}{2d}$$  
Then the value of (x) can be substituted back into either circle's equation to solve for (y). Substituting (x) into the equation for circle A:
  $$y^2 = r_1^2 - x^2$$  
Finally, the code is given:
```glsl
float sdf_moon(vec2 P, float r1, float r2, float d ) 
{
    P.y = abs(P.y);
    float a = (r1*r1 - r2*r2 + d*d)/(2.0*d);
    float b = sqrt(max(r1*r1-a*a,0.0));

    vec2 PointC = vec2(a, b);
    vec2 PointB = vec2(d, 0.);
    vec2 PointD = vec2(0., 0.);
    vec2 VectorCB = PointB - PointC;
    vec2 VectorDC = PointC - PointD;
    vec2 VectorCP = P - PointC;
    vec2 VectorDP = P - PointD;

    float t1 = cross2(VectorCB, VectorCP);
    float t2 = cross2(VectorDC, VectorDP);

    if (t1  > 0.0 && t2 < 0.0) {
       return distance(P,  PointC);
    }
    
    return max(
        r2 - distance(P, PointB),
        length(P) - r1
    );
   
}
```

## Heart

- geogebra: [https://www.geogebra.org/classic/hepb57fg](https://www.geogebra.org/classic/hepb57fg)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713010232990-b55ae711-ed61-47b2-b0ef-bac10b5cf722.gif#averageHue=%23fefefe&clientId=u022418d4-847f-4&from=paste&height=429&id=ud2039bee&originHeight=858&originWidth=1280&originalType=binary&ratio=2&rotation=0&showTitle=false&size=404653&status=done&style=none&taskId=ub420e725-d955-488c-ba37-80733cc151b&title=&width=640" width="720"/></kbd>

To draw a heart as referenced in the illustration above, the distance outside of the heart can be converted into the SDF  of line segment $EC$ and circle $D$ . The distance inside the heart, on the left side of vector $BC$ , is the distance to the circle, and on the right side, it is the shortest distance to point $B$ or the line segment $EC$ . Finally, the following code is provided:
```glsl
float sd_heart( in vec2 P, float r )
{
    P.x = abs(P.x);
    vec2 PointB = vec2(0., r);
    vec2 PointA = vec2(r, 0.0);
    vec2 PointC = vec2(0.5*r, 0.5*r);
    vec2 PointD = vec2(0.25 * r, 0.75 *r );
    vec2 VectorBA = PointA - PointB;
    vec2 VectorBP = P - PointB;

    float t = cross2(VectorBA, VectorBP);
   if (t > 0.0) {
       return distance(P, PointD) -  0.25 * r * sqrt(2.);
    }

    float hh = clamp(dot(P, PointC) / dot(PointC, PointC), 0., 1.);
    return min(
      distance(P, PointB),
      length(P-hh*PointC)
    ) * sign(P.x-P.y);

}
```
