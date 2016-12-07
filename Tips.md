언리얼할 때 알면 편한 팁들

### Visual Studio Debugger

비쥬얼 스튜디오 프로젝트 만들고 오른쪽 솔루션 탐색기에서 게임 프로젝트를 자기 시작 프로젝트로 만든 다음 **로컬 Windows 디버거**를 누르면 비쥬얼 스튜디오 디버거 걸린 상태에서 에디터가 켜집니다. 자꾸 게임 죽는데 어디서 죽는지 모르겠거나 할 때 중단점 걸고 확인 가능하기 때문에 편리함.

### Widget Component 안보일 때

화면에 위젯 컴포넌트 부착된 액터들이 가끔 안 보일 때가 있습니다. 이럴 때 언리얼 에디터 메뉴에 창 - 뷰포트 - 뷰포트 2 누른다음에 뜬 뷰포트 2 다시 끄면 에디터 창에서도 잘 보이게 됩니다.

### 컴파일돼야하는데 이상하게 컴파일 안 될 때

Binaries, Intermediate, Saved 폴더 싹 다 지우고 다시 빌드하면 될 때가 많습니다.


### windows.h 에서 UINT, DWORD, ... 관련 에러가 발생 할 때

LibOVR의 Header를 Include 할 때, window.h 에서 정의한 UINT, DWORD 같은 타입의 에러가 발생하면 아래와 같이 사용해야 한다.

  #include "AllowWindowsPlatformTypes.h"

  #include "xxx.h"

  #include "HideWindowsPlatformTypes.h"