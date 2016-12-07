
### Universal menu pause

[포럼 링크](https://forums.oculus.com/developer/discussion/43104/unreal-project-isnt-stoped)

![screenshot](https://15254b2dcaab7f5478ab-24461f391e20b7336331d5789078af53.ssl.cf1.rackcdn.com/oculus.vanillacommunities.com/editor/y6/h5fpc1zpwioo.jpg)

오큘러스에서 지네들 Universal Menu 켰을 때 게임이 자동으로 정지되지 않는데, 이런 식으로 액터 구성해 넣으면 정지시킬 수 있음. 오큘러스 가이드라인에 있는 내용이라 준수해야됨(나중에 SDK 업데이트되면 퍼즈 자동으로 해주지 않을까?)


### Touch Sample

[다운로드 링크 (Reality Reflection Google Drive, RR Member Only)](https://drive.google.com/open?id=0BxyXOpwaymNPQzJSaU9FaHU1WVk)

오큘러스에서 제공해준 Touch 예제입니다. Touch Launching Title 개발사에게만 제공해준 Confidential 자료입니다. Touch / Hand Asset의 애니메이션 동작과 Object를 Grab 하는 예제 코드가 포함되어 있습니다.

예제가 필요한 사람
- Touch/Hand 애니메이션이 모두 적용된 Blueprint가 필요한 사람
- Oculus HMD와 Touch Controller를 처음 셋업해 보는 사람


### Touch 움직임이 튐

MotionController Component에서 Disable Low Latency Update를 체크해주면 문제가 해결된다.


### Sound Output 정책

오큘러스 정책에 따라 System default output 설정보다 Oculus App의 설정이 우선됨.
(Oculus App, Gear Icon > Settings > Devices > Rift > VR Audio Output, and select “Windows Default”)
FMOD와 같은 외부 플러그인은 System default output으로 사운드를 출력하므로 강제로 오큘러스 헤드셋의 GUID를 가져와서 System default output을 변경해주는 코드를 추가해야 한다.

  #include "ThirdParty/Oculus/LibOVR/LibOVR_1_0_0/include/OVR_CAPI_Audio.h"

LibOVR의 Header를 Include 할 때, window.h 에서 정의한 UINT, DWORD 같은 타입의 에러가 발생하면 아래와 같이 사용해야 한다.

  #include "AllowWindowsPlatformTypes.h"

  #include "ThirdParty/Oculus/LibOVR/LibOVR_1_0_0/include/OVR_CAPI_Audio.h"

  #include "HideWindowsPlatformTypes.h"

그리고 ovr_GetAudioDeviceOutGuid() 호출 전에 auto result = ::ovr_Initialize(nullptr); 초기화 해야 한다.

[Oculus Document 링크](https://developer3.oculus.com/documentation/pcsdk/latest/concepts/dg-vr-audio/)
