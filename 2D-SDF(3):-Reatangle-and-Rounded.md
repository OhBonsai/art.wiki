## Rectangle
- geogebra [https://www.geogebra.org/classic/gae9k8gb](https://www.geogebra.org/classic/gae9k8gb)
- shadertoy [https://www.shadertoy.com/view/MctGWX](https://www.shadertoy.com/view/MctGWX)

<img src="https://cdn.nlark.com/yuque/0/2024/svg/1780674/1712233231693-9e723a0a-7254-4034-8802-90cd4e276206.svg#clientId=ubc17d6c8-8edc-4&from=drop&id=uadda5cfb&originHeight=689&originWidth=1120&originalType=binary&ratio=2&rotation=0&showTitle=false&size=62055&status=done&style=stroke&taskId=u4f942745-9e69-4fcd-951f-a901839ed88&title=" width="720"/>

A rectangle can be defined by its center point, width and heigth. There are manly three cases for the distribution of a point's position with respect to the rectangle:

1. **P1 inside the reactangle:** for points inside the reactangle, the signed distance to the nearest boundary is negative. where the absoulute value is the minimum distance to the nearest edge.
2. **P2, P3 Outside. Aligned Horizontally or vertically**: if a Point lies on an extension of the rectangle's side(i.e, aligned vertically or horizontally), the nearest distance will be the straight-line distance to the nearest edge.
3. **P4 outside, Not Aligned with Any Edge:** For points outside the rectangle that are neither parallel nor perpendicular to hte edges, the nearest distance is the Euclidean distance to the closest cornner of the rectangle.

Assume the rectangle's center $C(x_c, y_c)$ is at center of corrdinate  $C(0, 0)$. with width $w$ and height $h$, and any point $P(x, y)$. Due to the symmetry of the coordinate axes, we only need to consider the four cases in the first quadrant; for other quadrant, the distances can be translated to the first quadrant through the absolute value. 

1. Compute the distance from $P$ along horizontal and vertical directions to the boundaries of the rectangle $dx = x - w/2$ , $dy = y - h/2$
2. Depending on the signs of $dx$ and $dy$ , we can determine how to calculate the distance $d$
   1. `dx<0 and dy<0`: $d = max(dx,  dy)$ 
   2. **P2, P3 Outside. Aligned Horizontally or vertically**, i.e.,`oneOf(dx,dy) < 0` $d = max(dx,  dy)$ 
   3. **P4 outside, Not Aligned with Any Edge:** i.e.,`dx>0 and dy>0` $d = \sqrt{dx^2 + dy^2}$

this becomes very clear and straightforward in shader code
```glsl
float sdf_rectangle1(vec2 pct, vec2 wh) {
  vec2 dxy = abs(pct) - wh;
  if (dxy.x > 0. && dxy.y >0.) {
    return length(dxy);
  } else {
    return max(dxy.x, dxy.y);
  }
}
```
However, it's important to note the shader prefer to avoid`if else`statements. Consider how to combine two conditions into a single statement. particularly for cases 2 and 3 
$d = \sqrt{max(dx, 0)^2 + max(dy, 0)^2}$
In GLSL, vectors support the max function, which allows further simplification to max(dxy, vec2(0.)), However, this formula doesn't apply to case 1 as the result would be 0. Therefore, 
$max(min(dx, 0), min(dy,0))$
This formula results in 0 for cases 2 and 3. Consequently, to achieve the final result. we can simply add the two formulas together. The shader code follows as such:
```glsl
float sdf_rectangle2(vec2 pct, vec2 wh) {
  vec2 dxy = abs(pct) - wh;
  return length(max(dxy, 0.0)) + max(min(dxy.x, 0.0), min(dxy.y, 0.0));
}
```
Then we got this :)

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712222866338-657e64a9-24c9-4047-834a-4ef908470329.gif#averageHue=%2375fcd8&clientId=ua7463583-0ece-4&from=drop&id=u3bb0913b&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=622573&status=done&style=none&taskId=ud7be6038-e277-48ea-b24d-bbc6baeae5e&title=" width="720"/>

## Rounded

- geogebra [https://geogebra.org/classic/hswjqp87](https://geogebra.org/classic/hswjqp87)
- shadertoy [https://www.shadertoy.com/view/MctGWX](https://www.shadertoy.com/view/MctGWX)

<img src="https://cdn.nlark.com/yuque/0/2024/svg/1780674/1712233018041-270699f6-73ff-4a9d-9aa4-bac7ec285641.svg#clientId=ubc17d6c8-8edc-4&from=drop&id=u07ae764b&originHeight=689&originWidth=1108&originalType=binary&ratio=2&rotation=0&showTitle=false&size=53953&status=done&style=stroke&taskId=u238291bc-c352-40e5-a29b-d6a7aba05f3&title=" width="720"/>

Implementing rounded corners is quite straightforward. as illustrated above. The inner rectangle represetns the actual rectangle. and by increasing the inner rectangle's corners by the radius of the rounding, you can obtain the `distance`. Then, by subtracting the raidus. you can achieve the rounded corner effect. the specific code is as follows

```glsl
float sdf_rounded_rectangle(vec2 pct, vec2 wh, float radius) {
  vec2 dxy = abs(pct) - wh + radius;
  return length(max(dxy, 0.0)) +  // one of (dx, dy) greater than 0 
          max(min(dxy.x, 0.0), min(dxy.y, 0.0))- // dx, dy lower than 0
          radius;
}
```

Then we got this :)

<img src="https://cdn.nlark.com/yuque/0/2024/gif/1780674/1712233422331-2031c477-0f4b-4b01-af5a-d2be82dc8f01.gif#averageHue=%23c3c3c3&clientId=ubc17d6c8-8edc-4&from=drop&id=u773c9d6d&originHeight=540&originWidth=960&originalType=binary&ratio=2&rotation=0&showTitle=false&size=596177&status=done&style=stroke&taskId=ud5515ca8-c4c8-42e7-a3e0-ed7f568c3f4&title=" width="720"/>
