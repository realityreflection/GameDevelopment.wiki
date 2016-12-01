# FBX Import and Unreal Engine LightMap

["Baked Lighting" and "Lightmaps"](https://www.youtube.com/watch?v=-sJsR0y7R8U)

["UDK: 18 Important Principles for Creating/Using Lightmaps (Lightmapping Basics)"](http://www.worldofleveldesign.com/categories/udk/udk-lightmaps-01-basics-and-important-principles-for-creating-using-lightmaps.php)

- Light map이란 baked lighting 결과를 이미지 파일로 저장해 놓은 것이다.
- Unreal Engine에서는 static, stationary 타입의 light는 runtime에 lighting을 계산하지 않고 미리 계산된 light map을 이용하여 lighting을 한다.
- Unreal에서 자동으로 Light map을 생성 할 때에는 오브젝트들의 texture UV map을 이용한다.
- 미리 Light map 생성에 사용할 UV map을 만들어 줄 경우, 일반적으로 channel 1(second UV channel)에 세팅한다.
- UV map 세팅이 제대로 되어 있지 않으면 제대로 lighting이 되지 않는다. (ex. Light build 했을때 오브젝트가 검정색으로 보인다던지, 어두운 부분의 색이 이상하다던지(Shadow bleed), 밝은 부분의 그림자가 이상하다(Light bleed)던지 etc..)

## Light map 생성을 위한 UV map 생성시 주의사항

1. Channel 0에는 텍스쳐링을 위한 UV를 넣고, Channel 1에는 Light map을 위한 UV를 넣어 둔다. (인덱스는 바꿀 수 있지만 보통 일반적으로 이렇게 한다고 합니다. LightMap을 위한 UV Channel을 1이 아닌 다른 번호로 설정도 가능)

2. Light map을 위한 UV map에서는 face끼리 overlap이 없어야 한다.

3. UV map은 gridline에 딱 snap되어 있어야 된다. (UV map gridline은 16* 16 사이즈 혹은 32 * 32)
