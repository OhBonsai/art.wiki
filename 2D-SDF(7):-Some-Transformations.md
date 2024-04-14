## Rotation and Translation 
- shadertoy: [https://www.shadertoy.com/view/4cVGzc](https://www.shadertoy.com/view/4cVGzc)

Transformations of shapes in a coordinate system can be accomplished by the inverse transformation of the coordinate system. However, there's an issue that I haven't figured out—after combining rotation and translation, an infinite value appears. I'm not sure if it's an issue with the built-in inverse function or a logical problem. This is reflected in the image by the disappearance of the inner circle. Let's review here the translation and rotation matrices (linear transformations).
```glsl
  float dx = sin(iTime/3.0);
  float dy = cos(iTime/3.0);
  mat3 translationMatrix = mat3(
      1, 0, dx,
      0, 1, dy,
      0, 0, 0
  );
  
  float theta = PI * (abs(sin(iTime/3.0)) + 0.1);
  mat3 rotationMatrix = mat3(
      cos(theta), -sin(theta), 0,
      sin(theta), cos(theta), 0,
      0, 0, 0
  );
```
## Scaling
Scaling is done by compressing/expanding space, so the final distance needs to be expanded/compressed back inversely. The calculation for uniform scaling is very simple, but it is impossible to do general non-uniform scaling and still obtain a correct SDF, because the information about the dimensions is lost. Here is IQ's code directly.
```glsl
float opScale( in vec3 p, in float s, in sdf3d primitive )
{
    return primitive(p/s)*s;
}
```
## Rounded
Rounding means pulling the outer arcs of corners inwards. The operation to perform is to stretch the coordinate system outwards along the direction of the corner (similar to the normal direction of a 3D surface), and then subtract the corresponding stretched amount from the final distance obtained. In terms of code, there will be an addition operation followed by a subtraction operation.
### Star

- [https://www.shadertoy.com/view/McG3zc](https://www.shadertoy.com/view/McG3zc)

For rounded star, the radius of the polar coordinates that are pulled outward. 

<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713064394828-cceeecc5-9736-4422-87bc-4230dd48a0a1.gif#averageHue=%23c48447&clientId=u74bcfa82-ea55-4&from=paste&height=270&id=pHl35&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=957793&status=done&style=none&taskId=uc34c22ac-0233-489d-912f-bccca032ab3&title=&width=480" width="720"/></kbd>

Compared to the previous general star SDF function, the changes are
```glsl
float roundR = 0.3;

//+ polar_P = vec2(length(P) + roundR, theta2);
//- polar_P = vec2(length(P)         , theta2);

//+ return sign(cross2(v2, v1)) * length(v1-h*v2) - roundR; 
//- return sign(cross2(v2, v1)) * length(v1-h*v2)         ; 
```
### Polygon

- [https://www.shadertoy.com/view/McV3zV](https://www.shadertoy.com/view/McV3zV)
- [https://www.geogebra.org/graphing/kn6kd5d8](https://www.geogebra.org/graphing/kn6kd5d8)

The code was obtained through continuous debugging and observation of the image. I can't clearly explain it now, I can only write it based on feeling. The basic idea is to scale the radius in polar coordinates as well. After completing the derivation of the previous SDF, readers should be able to get a feel for it too.

<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713062572123-eabc2c0a-6d43-4d19-be34-4180c904d16c.gif#averageHue=%23b2763c&clientId=u74bcfa82-ea55-4&from=paste&height=270&id=HdzHN&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=2540081&status=done&style=none&taskId=u32ca4e52-7377-442f-bf87-63d00ff408b&title=&width=480" width="720"/></kbd>

In the following code ,why does line 44 subtract  $roundR * abs(cos(delta/2.))$ ? My guess is that it is to scale to he edge and this value was also determined experimentally...
```glsl
float rounded_polygon(vec2 P, float radius, int sides) {
    // get polar angle
    float angle = atan(P.y, P.x);
    // make angle to range [0, 2*PI]
    angle = P.y > 0. ? angle: angle + PI * 2.;

    // get each piece angle
    float delta = 2. * PI / float(sides);
    // how many pieces?
    float areaNumber = floor(angle / delta);
    
    // start angle of current piece
    float theta1 = delta * areaNumber;
    // end angle of current piece
    float theta2 = delta * (areaNumber + 1.0);
   
    float roundR = -abs(sin(iTime / 2.)) * 1.5  ;
    float radius2 = -radius - roundR;
    radius2 = -abs(radius2);

    // start point on current piece
    vec2 POINT_A       = vec2(radius2  * cos(theta1), radius2 * sin(theta1) );
    // end point on current piece
    vec2 POINT_A_Prime = vec2(radius2 * cos(theta2), radius2 * sin(theta2) );
    // the middle of startPoint and endPoint
    vec2 POINT_D       = (POINT_A + POINT_A_Prime)/2.0;
    // corrdinate center
    vec2 POINT_O       = vec2(0.0); 
    // start axis of current piece
    vec2 iAxis1   =  vec2(-POINT_O+POINT_A);
    for (int i=0; i<2; i++) {
        vec2 PP = P;
        if (i==1) {     // symmetrical for area2
            PP = symmetrical_point(P, POINT_D);
        }      
        vec2 vector1  = vec2(PP - POINT_A);
        float a1 = vector_angle(iAxis1, vector1);
        if (a1 <  (delta / 2.0)) {
            return length(vector1)-roundR * abs(cos(delta/2.)) ;
        }
    }
    
    // area 3 
    float theta = mod(angle, delta) - delta / 2.0;
    float l1 =  (length(P) + roundR) * cos(theta) - length(POINT_D) - roundR;
    return l1;
}
```
## Annular

- [https://www.shadertoy.com/view/MfG3zc](https://www.shadertoy.com/view/MfG3zc)

Understanding the SDF of 2D graphics as the distance from the edge, where the interior of the shape is negative and the exterior is positive, an Annular actually fits very directly. The function is represented as follows:
```glsl
float op_annular_circle( in vec2 p, in float r1 , float r2)
{
  return abs(length(p) - r1 ) - r2;
}
```

<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713065841593-fbf10da9-46b5-4c41-b51d-81f0e5b06f9e.gif#averageHue=%23b0733b&clientId=u74bcfa82-ea55-4&from=paste&height=270&id=nmXyx&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=967885&status=done&style=none&taskId=ubaed6432-9153-4914-a181-ea1543c8c1b&title=&width=480" width="720"/></kbd>


## Elongation

- [https://www.shadertoy.com/view/MfG3zc](https://www.shadertoy.com/view/MfG3zc)
- [https://www.geogebra.org/classic/wq2wagh3](https://www.geogebra.org/classic/wq2wagh3)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713073417491-a9b31173-1d60-4abd-a166-3083db5ca606.gif#averageHue=%23fdfdfd&clientId=u74bcfa82-ea55-4&from=paste&height=431&id=AZi5y&originHeight=862&originWidth=1280&originalType=binary&ratio=2&rotation=0&showTitle=false&size=959347&status=done&style=none&taskId=u63ddd56b-6e4b-472c-9148-e3b3cfdcc6e&title=&width=640" width="720"/></kbd>

If a circle is to be elongated along the X-axis, assuming point A1 has coordinates (d, 0), from the perspective of the coordinate axis, it involves mapping all points within lines $CD$ and $C_1D_1$ to their projection points on $CD$ . That is, the x-values of all points within $CD$ and $C_1D_1$ become 0. Meanwhile, the x-values of all points outside $C_1D_1$ are reduced by $d$ ,  then we got code.
```glsl
float sdf_elongate_circle1(vec2 p,  float r, float xv ) {
    p.x = p.x > 0.0 ? max(p.x - xv, 0.0 ) : p.x;
    return length(p) - r;
}
```
If we want to elongate towards the negative direction of the x-axis as well, 
```glsl
float sdf_elongate_circle1(vec2 p,  float r, float xv ) {
    p.x = p.x > 0.0 ? max(p.x - xv, 0.0 ) : p.x;
    p.x = p.x < 0.0 ? min(p.x + xv, 0.0 ) : p.x;
    return length(p) - r;
}
```
the processing for the y-axis is no different from that for the x-axis, so we have 
```glsl
float sdf_elongate_circle1(vec2 p,  float r, float xv, float yv ) {
    p.x = p.x > 0.0 ? max(p.x - xv, 0.0 ) : p.x;
    p.x = p.x < 0.0 ? min(p.x + xv, 0.0 ) : p.x;
    p.y = p.y > 0.0 ? max(p.y - yv, 0.0 ) : p.y;
    p.y = p.y < 0.0 ? min(p.y + yv, 0.0 ) : p.y;
    return length(p) - r;
}
```
Four conditional statements that can be combined into the clamp function.
```glsl
float sdf_elongate_circle3(vec2 p,  float r, vec2 h ) {
    p = p - clamp(p, -h, h);
    return length(p) - r;
}
```
Finaly we got this :)

<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1713074582323-641f0c3d-b285-414a-83f1-25229c25ae0d.gif#averageHue=%23040500&clientId=u74bcfa82-ea55-4&from=paste&height=270&id=FI5uZ&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=870218&status=done&style=none&taskId=ua406cc64-4dac-4c6b-afd4-6f7abf78ec0&title=&width=480" width="720"/></kbd>

## Change of Metric
The most crucial function in distance fields is Length. This distance is the Euclidean distance. The method for calculating the distance is
  $$length=\sqrt{x^2+y^2}$$  
If the function for calculating this distance becomes 
  $$length_n = \sqrt[n]{x^n + y^n}$$  
Different values of (n) will bring some interesting changes to the shape, making the visual effect rounder... However, IQ, the great master of this domain, does not recommend this transformation, because it will affect the results of raymarching.




