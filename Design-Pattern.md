
디자인 패턴이라고 하긴 좀 거창하지만.. 게임 개발하다보면 자주 나오는 구조인데 언리얼에서 적합한 형태가 뭔지 몰라 헤맸던 것들 어떤 식으로 해결하면 좋은지 사례들 모음집 정도로 정리해서 적으면 좋을 것 같습니다.

### UI Binding

UMG(위젯 블루프린트)로 작업하다보면 특정 값이 바뀌는 거에 따라서 화면에 보이는 텍스트를 바꾸거나 색깔을 바꾸거나 해야하는 경우가 굉장히 많은데, 이 걸 블루프린트 Tick 함수에다가 일일히 작성하면 그래프가 꼬여서 굉장히 복잡해진다. 이럴 때 일일히 Tick 함수에 넣지 말고, 함수 바인딩 기능을 쓰면 편하다. UMG 디자이너 창에서 값에 보면 옆에 **바인드**라는 버튼이 있는데, 이 버튼을 눌러서 함수 하나 만들어가지고 값을 바인딩하면 블루프린트를 좀 깔끔하게 관리할 수 있음.

### Singleton

UObject 같은 걸 씬 상관없이 계속 유지해서 쓰고 싶은데(싱글톤) 씬 넘어가면 자동으로 파괴되기 때문에 그냥은 못 씁니다. 이 때 UObject의 경우 **[AttachToRoot](https://docs.unrealengine.com/latest/INT/API/Runtime/CoreUObject/UObject/UObjectBaseUtility/AddToRoot/index.html)** 를 쓰면 메모리 회수가 자동으로 되지 않습니다. 그래서 그냥 싱글톤 만들듯이 하고 만들어진 객체에 `AttachToRoot` 호출해주면 쉽게 싱글톤처럼 쓸 수있음. 물론 싱글톤 자체를 최대한 안 쓰는게 좋겠지만요

ex)
```C++
static USumObject* GetInstance()
{
	if (Instance == nullptr)
	{
		Instance = NewObject<USumObject>();
		Instance->AddToRoot();
	}

	return Instance;
}
```

### 