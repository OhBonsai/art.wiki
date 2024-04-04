## Shader Ripple
- shadertoy: [https://www.shadertoy.com/view/XcdGzX](https://www.shadertoy.com/view/XcdGzX)
- geogebra: [https://www.geogebra.org/classic/hzn9s6cn](https://www.geogebra.org/classic/hzn9s6cn)

Firstly, Add a beautiful ripple to the circle for displaying $distance$

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1711987235785-45460653-c9f7-4daf-948b-320c53d3aaa0.gif#averageHue=%23fbfbfb&clientId=u357d961f-0205-4&from=drop&height=209&id=xijT0&originHeight=563&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=1876806&status=done&style=none&taskId=u6f744fe8-bf59-472c-a967-e0a306b38fc&title=&width=356" width="360"/>
<img src="https://cdn.nlark.com/yuque/0/2024/jpeg/1780674/1712066554841-d5a513f2-836d-454c-901e-5ee0b7d69f53.jpeg#averageHue=%23f1f1f1&clientId=uc84af704-6e06-4&from=drop&height=205&id=dy3yH&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=12792&status=done&style=stroke&taskId=uce2907eb-ad2c-43ae-b445-94981d3a4a8&title=&width=364" width="360" style="border: 1px solid black"/>

$f(x) = e^x$ `exp(x)`can make value approach 1.0

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712068286571-97476f47-f966-4c47-99d3-52536fae30bb.gif#averageHue=%23f9f9f9&clientId=u5b7ee465-5e8f-4&from=drop&height=213&id=EhKOh&originHeight=430&originWidth=720&originalType=binary&ratio=2&rotation=0&showTitle=false&size=890665&status=done&style=stroke&taskId=ueb3ac426-bebe-4698-a961-78f0a7d78ad&title=&width=357" width="360"/>
<img src="https://cdn.nlark.com/yuque/0/2024/jpeg/1780674/1712066925089-9563e4c3-5505-492b-b4b8-1633f5d0cad9.jpeg#averageHue=%23c1c1c1&clientId=u5b7ee465-5e8f-4&from=drop&height=197&id=fDPWl&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=74173&status=done&style=stroke&taskId=uaee4122a-92e6-47c1-968a-bff746742b7&title=&width=350" width="360"/>

$f(x) = sin(n \times x)$  the `sin` function can generate regular waves. In GLSLShading, `n` typically represents the **frequency** or wavenumber. the **frequency** controls the number of wave peaks wihtin a cycle. effectively make the wavelength shorter and the wave peaks more compact. 

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712068352289-19bfab60-c233-4df8-866e-c46b3458bb0c.gif#averageHue=%23f9f8f8&clientId=u5b7ee465-5e8f-4&from=drop&height=213&id=w1eEY&originHeight=430&originWidth=720&originalType=binary&ratio=2&rotation=0&showTitle=false&size=505845&status=done&style=stroke&taskId=u7dcb2f57-56c2-450b-aeef-05d9f8922a7&title=&width=356" width="360"/>

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1711986043160-bfa34df2-8e0c-451e-8072-76cb005b7c89.gif#averageHue=%2303bf69&clientId=u89a8eace-b9ca-4&from=drop&height=204&id=F2999&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=3806787&status=done&style=stroke&taskId=ub6eef67b-40e8-4b21-a601-a17fe5be9f6&title=&width=362" width="360"/>


$f(x) = sin(n \times x - m * uTime)$ `m*uTime` represents a dynamic phase shift over time.  enabling the creation of animated wave patterns. 

## Segment

- geogebra: [https://www.geogebra.org/classic/pnzuxsmy](https://www.geogebra.org/classic/pnzuxsmy)
- shadertoy: [https://www.shadertoy.com/view/4ftGDj](https://www.shadertoy.com/view/4ftGDj)

Assuming there's a line segement(A, B) in space, the shortest distance from all points in space to this line segment can be categorized into three scenarios:

1. For a point $P$ lying between A and B, the distance is hte pependicular distance from the point to he line AB.
2. For a point $P$ outside of AB and closter to the point B, the shortest distance is the distance from $P$ to the point $B$
3. For a point $P$ outside of AB and closer to the point A, the shortest distance is the distance from $P$ to hte point A

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1711972667732-a620cb34-b71b-49e8-af11-5797f9e7b3c6.gif#averageHue=%23fdfdfd&clientId=u91b81e43-77a3-4&from=paste&height=319&id=Sbtqt&originHeight=637&originWidth=1000&originalType=binary&ratio=2&rotation=0&showTitle=false&size=500887&status=done&style=stroke&taskId=ua4933ab5-2850-436d-b2fa-3f6f438683f&title=&width=500" width="720"/>


An intuitive method to determine this is to calculate the lengths of the three vectors $\overrightarrow{PB}$ $\overrightarrow{PA}$ $\overrightarrow{PC}$ . And the shorest of these lengths can be taken as the solution . 

1. for the point $P1$ ， The length of the vetor $\overrightarrow{PC}$ can be using the angle $\theta$ between $\overrightarrow{PA}$ $\overrightarrow{PB}$ ，and then calculating $sin(\theta) \times ||\overrightarrow{PA}||$. $\theta$ can be determined via the dot product of the vectors.Note the parameter $hh$ in the figure，whic represents the radito of the length of the projection of $P$ onto $AB$ to the length of $AB$ .  Only if this value $hh$ lies within the interval $(0, 1)$
2. For a point  $P2$ $P3$ outside AB,  Directly take the minimum of the two distance 
```glsl
float sd_segment(vec2 pct, vec2 pa, vec2 pb) {
    vec2 v1 = pct - pa;
    vec2 v2 = pb - pa;
    vec2 v3 = pct - pb;
    
    
    float hh = dot(v1, v2) / length(v2) / length(v2);
    
    if (0. < hh && hh < 1.0) {
        float theta = acos(dot(v1 ,v2) /length(v1)/length(v2));
        float d1 = sin(theta) * length(v1);
        return d1;
    } else {
        return min(length(v1), length(v3)) ;
    }
}
```
Here, we can optimize the code. The length of the vetor $\overrightarrow{PC}$  is actually $\overrightarrow{PA} - \overrightarrow{AC}$ . The $\overrightarrow{AC}$ can be determined by $hh$, We already know the value of $hh$. Moreover, when $hh<0$，The  distance is $Length(\overrightarrow{PA})$,and when $hh>1$, The distance is $Length(\overrightarrow{PB})$. Therefore, the code can be optimized as follows
```glsl
float sd_segment2(vec2 pct, vec2 pa, vec2 pb) {
    vec2 v1 = pct - pa;
    vec2 v2 = pb - pa;
    vec2 v3 = pct - pb;
    
    
    float hh = dot(v1, v2) / length(v2) / length(v2);

    if (hh < 0.0) {      
      return length(v1 - 0. * v2);
    } else if (0. < hh && hh < 1.0) {
        return length(v1 - hh * v2);
    } else {
        // v3 = v1 - v2 = pct -pb;
        return length(v1 - v2);
    }
}
```

Through the optimization mentioned above, one can notice the similarity between the three conditionals. By introducing the clamp function, we eliminate the need for if conditions, thus optimizing performance. Furthermore, by using `dot(v2, v2)`. We reduce the calculation of length by on instance. Ultimatly we arrive at hte final result
```glsl
float sd_segment3(vec2 pct, vec2 pa, vec2 pb) {
    vec2 v1 = pct - pa;
    vec2 v2 = pb - pa;
    float h = clamp(dot(v1,v2)/dot(v2,v2), 0.0, 1.0);
    return length(v1-h*v2); 
}
```

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712159416209-235ff1a2-f9ef-4696-9370-e6b6c86f2339.gif#averageHue=%2356a785&clientId=u5d6aeca2-5e27-4&from=drop&id=u3d2b6286&originHeight=540&originWidth=960&originalType=binary&ratio=1.25&rotation=0&showTitle=false&size=3461820&status=done&style=stroke&taskId=uef995feb-8f3a-4d95-86b1-01d573329c0&title=" width="720"/>
