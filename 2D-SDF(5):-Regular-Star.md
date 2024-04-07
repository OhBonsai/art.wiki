- geogebra [https://www.geogebra.org/classic/bvcg52pn](https://www.geogebra.org/classic/bvcg52pn)
- shadertoy [https://www.shadertoy.com/view/MfyGzW](https://www.shadertoy.com/view/MfyGzW)

The derivation of SDF for a generic star is very similar with regular ploygon. mainly involving three key points: 

- Poloar coordinate transformation
- Leveraging symmetry to simplify calculations
- Reducing the problem to the derivation of SDF for a Segment


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/jpeg/1780674/1712488351840-d49416e7-f9f8-4b30-b5b8-7036641e2a8f.jpeg#averageHue=%23fdfcfb&clientId=u7d4b90ea-b946-4&from=drop&id=ud72704a8&originHeight=953&originWidth=1600&originalType=binary&ratio=2&rotation=0&showTitle=false&size=149902&status=done&style=none&taskId=u60af3a4a-2cbd-40bd-b447-a97eebb6656&title=" width="720"/></kbd>

As shown in the diagram above, the position of $P$ can be diviided into four regions. In fact, it's only necessary to determine the positions of point $P1$ and $P4$ , then use the segment SDF.  TO facilitate the calculations. functions for converting between polar coordinates and cartesian coordinate systems ar introduced
```glsl
vec2 cartesianToPolar(vec2 cartesianCoords) {
    float r = length(cartesianCoords); // Radial distance
    float theta = atan(cartesianCoords.y, cartesianCoords.x); // Angle in radians
    return vec2(r, theta);
}


vec2 polarToCartesian(vec2 polarCoords) {
    float x = polarCoords.x * cos(polarCoords.y); // r * cos(theta)
    float y = polarCoords.x * sin(polarCoords.y); // r * sin(theta)
    return vec2(x, y);
}
```
Aussuming the current star shape has N angles, with an inner raidus of `inRadius` and a outer raidus of `outRadius`. Thus we have
  $$\delta = 2\pi / N$$  
The Polar coordinates for $P4$ are
  $$P4 = (r1, \delta / 2)$$  
From this, we have the following code
```glsl
float sdf_star(vec2 P, float outRadius, float inRadius, int sides) {
    float angle = atan(P.y, P.x);
    angle = P.y > 0. ? angle: angle + PI * 2.;
    
    float delta = 2. * PI / float(sides);
    float theta = mod(angle, delta) - delta / 2.0;
    float pieceIdx = floor(angle / delta);

    // start angle of current piece
    float theta3 = delta * pieceIdx;
    vec2 polar_P1 = vec2(outRadius, theta3);    
    vec2 polar_P4 = vec2(inRadius, delta/2.0+theta3);
    
    // p and symmetrical p
    float theta2 = delta / 2.0 - abs(theta) + theta3;    
    vec2 polar_P = vec2(length(P), theta2); 

    // point
    vec2 P0 = polarToCartesian(polar_P);
    // segment a,b
    vec2 P1=  polarToCartesian(polar_P1);
    vec2 P4=  polarToCartesian(polar_P4);

    //segment sdf
    vec2 v1 = P0 - P4;
    vec2 v2 = P1 - P4;
    float h = clamp(dot(v1,v2)/dot(v2,v2), 0.0, 1.0);
    
     
    return sign(cross2(v2, v1)) * length(v1-h*v2); 

}
```

Finally, We got this :)


<kbd><img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712488963524-146933d7-b622-47bb-81f3-343ace8bd8fe.gif#averageHue=%23b4763c&clientId=u7d4b90ea-b946-4&from=drop&id=u1b3ee01b&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=1693504&status=done&style=none&taskId=ud0b46806-4b16-413b-b772-167cb6f577d&title=" width="720"/></kbd>

