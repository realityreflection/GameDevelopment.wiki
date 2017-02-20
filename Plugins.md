## Unreal Engine4 Plugins

재사용 가능한 컨텐츠들은 플러그인으로 묶어 놓는게 나중에 사용하기 편하다. 언리얼은 기본적으로 코드들을 하나의 모듈 형태로 묶어서 관리하는데, 이게 좀 복잡해서 처음에 플러그인 만들기가 좀 짜증나는 부분이 있음.

### 관련 문서

[An Introduction to UE4 Plugins](https://wiki.unrealengine.com/An_Introduction_to_UE4_Plugins)

[Plugins](https://docs.unrealengine.com/latest/INT/Programming/Plugins/)

### 주의 사항

만들고 나서, 타 플러그인에서 사용할 API가 포함된 애들의 경우 XXX_API(XXX는 모듈 이름)를 앞에 붙여줘야 함. 이거 안 붙이면 external link error 발생