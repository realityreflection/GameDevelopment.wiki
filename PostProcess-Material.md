# PostProcess Material

<https://docs.unrealengine.com/latest/INT/Resources/Showcases/Stylized/PostProcessing/>
<https://docs.unrealengine.com/latest/INT/Engine/Rendering/PostProcessEffects/PostProcessMaterials/PostProcessDemoMaterialOverview/>
## 제작방법
1. Create New Material
2. Details Panel -> Material Domain -> PostProcess

![Material Domain](https://github.com/realityreflection/GameDevelopment/blob/master/PostProcessMaterial/pp_mat1.PNG)

3. Details Panel ->Post Process Material-> Blendable Location을 원하는 값으로 설정

![Blendable Location](https://github.com/realityreflection/GameDevelopment/blob/master/PostProcessMaterial/pp_mat2.PNG)

4. 이제 SceneTexture 노드를 이용하여 원하는 값을 잘 사용해서 잘 만들면 된다.

![SceneTexture 노드](https://github.com/realityreflection/GameDevelopment/blob/master/PostProcessMaterial/pp_mat3.PNG)

## 적용방법
1. PostProcessVolume을 Scene에 setup한다.

 > 우리는 보통 VR 환경이니까 PostProcess에서 unbound에 check 해준다.
 > unbound에 check 하면 전체 scene에 postprocess volume이 적용된다.

2. Settings -> Blendables -> Array -> Array Element 추가 -> Choose -> Asset reference에 만들어 놓은 PostProcess Material 설정

![Blendables setup](https://github.com/realityreflection/GameDevelopment/blob/master/PostProcessMaterial/pp_mat0.PNG)
