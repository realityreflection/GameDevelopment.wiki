## [HLSL ddx, ddy](http://gamedev.stackexchange.com/questions/62648/what-does-ddx-hlsl-actually-do)


### Normal을 각 face마다 같은 값으로 넣어준다.

* ddx, ddy는 근접한 네개의 픽셀들의 차이를 알려주는 함수이다.

* position을 ddx, ddy하면 주변 픽셀과의 world position 차이 vector가 나오고 그 두 vector를 외적하면 두 vector면에 수직한 normal이 나온다.

![Normal for low poly style](https://github.com/realityreflection/GameDevelopment/blob/master/LowPolyStyleNormal/lowpoly_normal.PNG)