## How Computer Drawing 

At the end of the 19th century, a genre named Pointillism appeared in European painting. This style emphasized the separation of picture colors. Pure colors were applied to canvas in the form of small dots, which produced detailed hue under the visual mix. 

<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889402384-70f3557c-2f1b-4153-a1f8-8e15c788eeb9.png#averageHue=%23878150&clientId=u4ea9c5bd-ed83-4&from=paste&height=464&id=u3063a73e&originHeight=596&originWidth=750&originalType=url&ratio=2&rotation=0&showTitle=false&size=1039171&status=done&style=none&taskId=uc89720dc-cc07-4e07-a2f1-d937335b9c2&title=&width=584" width="540"/>

the painting method of this genre is computer painting. The screen consists of pixel points, which can use a coordinate. ( x , y ), For example, this point has several pixels from the upper edge of the screen and several pixels from the left edge of the screen. In computer drawing, this coordinate is generally used for habitual reasons. ( u , v ) to indicate. Each dot can display a different color. Red, green, blue different proportions of can be combined with any color, so any color can be used ( r , g , b ) to indicate. So if we want the computer to draw a picture, we need to tell the computer where to draw a color. The so-called graphic program is a function $color=f(position)$ location ( u , v ) is a self-scalar, color ( r , g , b) is dependent Variable 


## Languages and Tools

Engineers communicate with computers through different programming languages to let computers handle work. The text of different programming languages is a program.

- **Shader** is a program that tells computers how to draw pictures. shader it runs on a graphics processing unit (GPU) and is responsible for rendering graphics and special effects. shader it is mainly used for lighting, shadow, color and other effects of computer graphics. They are an indispensable part of modern graphics rendering pipelines. With the development of graphics processing hardware, shaders have become more and more powerful, allowing developers to achieve complex and realistic visual effects. 
- **ShaderToy** is a Shader online platform, specially designed for graphic programming enthusiasts, artists and developers. It allows users to create, share, and learn shaders. ShaderToy provides a unique environment where you can write shaders online and view their graphic effects in real time. This is very useful for learning graphic programming, experimenting with new visual effects and exploring the application of mathematics and algorithms in visual arts. 
- **GeoGebra** is a multifunctional mathematical software , specially designed for learning and teaching mathematics, covering everything from junior high school mathematics to university level. It combines geometry, algebra, tables, graphic drawing, statistics, calculus and other mathematical functions.

These are all the tools I used in the whole exploration process. , I will using ShaderToy write GLSL, use Geobebra to understand Shader . The following figure shows GeoGebra indicates the display screen.

<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889400778-865d7e52-2d37-47be-8c0c-fd24ce4cb0ad.png#averageHue=%23f8f8f8&clientId=u4ea9c5bd-ed83-4&from=paste&id=ub81296ac&originHeight=1452&originWidth=2178&originalType=url&ratio=2&rotation=0&showTitle=false&size=281707&status=done&style=none&taskId=u324a9c64-f81e-4045-8081-0bf6845cf49&title=" width="540"/>


## Draw a rectangle 

- geogebra: [https://www.geogebra.org/geometry/ypejvuhk](https://www.geogebra.org/geometry/ypejvuhk)
- shadertoy: [https://www.shadertoy.com/view/4c3GR2](https://www.shadertoy.com/view/4c3GR2)

If you want to draw a rectangle, how to express this function? $color=f(position)$. This rectangle takes the origin of the coordinate system as the center point,  And Length=1.2 Width=0.8 like below

<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889401794-8b5c5729-e11b-4b73-82ce-6f7bef071861.png#averageHue=%23e4e4e4&clientId=u4ea9c5bd-ed83-4&from=paste&id=u4e0f1176&originHeight=1432&originWidth=2084&originalType=url&ratio=2&rotation=0&showTitle=false&size=231040&status=done&style=none&taskId=ufb79fce6-afb6-4892-b036-2cabac5bccd&title=" width="540"/>

A very simple idea is that when x is at [-0.4, 0.4] and y is at [-0.6, 0.6], the color is painted black, and the others are all turned white. Try to turn this idea into a function.

```python
# current poisition
position = [x, y]

# draw function
if -0.6 < position.x < 0.6 and -0.4 < position.y < 0.4:
    draw(black)
else
    draw(white)
```
And It is very similar to write in glsl
```glsl
#define WHITE vec3(1.0)
#define BLACK vec3(0.0)

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{	
    // convert screen to [-1, 1] coordinate
    vec2 point = (2.0*fragCoord-iResolution.xy)/iResolution.y;
    if ( point.x < 0.6 && 
         point.x > -0.6 && 
         point.y < 0.4 && 
         point.y > -0.4) {  
        fragColor = vec4(BLACK,1.0);
    } else {
        fragColor = vec4(WHITE, 1.0);
    }
}
```


<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889400962-0ab7f73f-6d25-43b9-a1b6-b45c333bd474.png#averageHue=%23dcdcdc&clientId=u4ea9c5bd-ed83-4&from=paste&id=u9b1ad1fc&originHeight=900&originWidth=1600&originalType=url&ratio=2&rotation=0&showTitle=false&size=31549&status=done&style=stroke&taskId=u2f73ef40-6fac-4d85-8d5b-d2157ce6c2a&title=" width="540"/>

## Draw a circle 

- geogebra: [https://www.geogebra.org/geometry/yzd3g4cd](https://www.geogebra.org/geometry/yzd3g4cd)
- shadertoy: [https://www.shadertoy.com/view/Xf3GR2](https://www.shadertoy.com/view/Xf3GR2)

If you want to draw a rectangle, how to express this function? $color=f(position)$. This circle takes the origin of the coordinate system as the center point and raidus=0.5

<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889400467-4b60414d-07db-4916-81d1-38e9b9c50ed2.png#averageHue=%23f9f9f9&clientId=u4ea9c5bd-ed83-4&from=paste&id=ufe0fd6fe&originHeight=545&originWidth=772&originalType=url&ratio=2&rotation=0&showTitle=false&size=98885&status=done&style=none&taskId=u821e8ac1-319a-4138-91d7-56209d4e585&title=" width="540"/>

A very simple idea is that when position **distance **if the center point is less than 0.5, draw black; Otherwise, draw White
```glsl
# current poisition
position = [x, y]
center = [0, 0]
distance = distance(position, center)

# draw function
if distance < 0.5:
    draw(BLACK)
else:
    draw(WHITE)
```

<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889401231-125bebd1-9caf-4c26-96e6-47d681743977.png#averageHue=%23e2e2e2&clientId=u4ea9c5bd-ed83-4&from=paste&id=K3Fbc&originHeight=900&originWidth=1600&originalType=url&ratio=2&rotation=0&showTitle=false&size=43346&status=done&style=stroke&taskId=u1d700d14-f882-4a60-9e85-4b81739c21a&title=" width="540"/>

## Distance From Edge 

- geogebra: [https://www.geogebra.org/geometry/dxut48sa](https://www.geogebra.org/geometry/dxut48sa)
- shadertoy: [https://www.shadertoy.com/view/Xc3Gz2](https://www.shadertoy.com/view/Xc3Gz2)

the distance calculated in the previous part is the distance from the center. What if the target becomes the edge of the circle?

<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889401628-0532fbf4-2c19-4a66-96fe-96a2179b74a3.png#averageHue=%23f9f9f9&clientId=u4ea9c5bd-ed83-4&from=paste&id=u80c1058f&originHeight=607&originWidth=907&originalType=url&ratio=2&rotation=0&showTitle=false&size=140311&status=done&style=none&taskId=u40c87c97-687e-442e-a692-72462205ec4&title=" width="540"/>

If we use the distance from the edge as the color, the closer to the edge, the darker. You will get the blow picture
```glsl
    float radius = 0.8;
    float dist = abs(length(point) - radius);
    
    float grayColor = floor(dist * 20.0) / 20.0;
    fragColor = vec4(vec3(grayColor), 0.);
```


<img src="https://cdn.nlark.com/yuque/0/2024/png/1780674/1711889401795-019763f7-e3fa-4548-a083-363fbb2b1ba1.png#averageHue=%233d3d3d&clientId=u4ea9c5bd-ed83-4&from=paste&id=vKtFV&originHeight=747&originWidth=884&originalType=url&ratio=2&rotation=0&showTitle=false&size=187493&status=done&style=none&taskId=ua8347bc7-25f2-4d7b-845f-f92015047fb&title=" width="540"/>

## What is SDF
This leads to the concept of the title of this article. 2D SDF(Signed Distance Field) refers to a two-dimensional Signed Distance Field. SDF is a technique of computational geometry, which is used to represent the shortest distance between points and surfaces in a shape or scene, where "signed" means that the distance can be positive or negative. Positive numbers indicate that the point is outside the shape, negative numbers indicate that the point is inside the shape, and zero usually refers to the boundary of the shape.
SDF is a function defined at every point in two-dimensional space and is often used to quickly and easily represent complex shapes and scenes, especially in graphics and physical simulation. In two-dimensional space, SDF can describe the edges, inside and outside of lines, curves, polygons, etc. 
SDF has the following advantages

- simplified operation : SDF can make collision detection, light projection, and shape merging simple. 
- rendering efficiency : in graphics rendering, SDF can be used to quickly render high-quality smooth edges, especially in text rendering and vector graphics. 
- easy to deform and combine : SDF can easily implement shape deformation and Boolean operations between different shapes (such as intersection, union, and difference sets)
