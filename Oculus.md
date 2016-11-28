
### Universal menu pause

[포럼 링크](https://forums.oculus.com/developer/discussion/43104/unreal-project-isnt-stoped)

![screenshot](https://15254b2dcaab7f5478ab-24461f391e20b7336331d5789078af53.ssl.cf1.rackcdn.com/oculus.vanillacommunities.com/editor/y6/h5fpc1zpwioo.jpg)

오큘러스에서 지네들 Universal Menu 켰을 때 게임이 자동으로 정지되지 않는데, 이런 식으로 액터 구성해 넣으면 정지시킬 수 있음. 오큘러스 가이드라인에 있는 내용이라 준수해야됨(나중에 SDK 업데이트되면 퍼즈 자동으로 해주지 않을까?)


### Oculus Touch Sample

[다운로드 링크 (Reality Reflection Google Drive, RR Member Only)](https://drive.google.com/open?id=0BxyXOpwaymNPQzJSaU9FaHU1WVk)

오큘러스에서 제공해준 Touch 예제입니다. Touch Launching Title 개발사에게만 제공해준 Confidential 자료입니다. Touch / Hand Asset의 애니메이션 동작과 Object를 Grab 하는 예제 코드가 포함되어 있습니다.

예제가 필요한 사람
- Touch/Hand 애니메이션이 모두 적용된 Blueprint가 필요한 사람
- Oculus HMD와 Touch Controller를 처음 셋업해 보는 사람

### Oculus Touch 움직임이 튐

MotionController


### Oculus Sound Output 정책

오큘러스 정책에 따라 System default output 설정을 무시하고 오큘러스 헤드셋으로 사운드가 나오도록 해야 한다.
UE4 내장된 사운드 모듈을 사용하면 강제로 오큘러스 헤드셋으로 출력을 하지만 FMOD와 같은 외부 플러그인은 System default output으로 사운드를 출력 한다.

[Oculus Document 링크](https://developer3.oculus.com/documentation/pcsdk/latest/concepts/dg-vr-audio/)

`ERRCHECK(FMOD::System_Create(&sys));`
`GUIDguid;`
`ovr_GetAudioDeviceOutGuid(&guid);`
 
`intdriverCount=0;`
`sys->getNumDrivers(&driverCount);`
 
`intdriver=0;`
`while(driver<driverCount)`
`{`
        `charname[256]={0};`
        `FMOD_GUIDfmodGuid={0};`
        `sys->getDriverInfo(driver,name,256,&fmodGuid,nullptr,nullptr,nullptr);`
 
        `if(guid.Data1==fmodGuid.Data1&&`
                `guid.Data2==fmodGuid.Data2&&`
                `guid.Data3==fmodGuid.Data3&&`
                `memcmp(guid.Data4,fmodGuid.Data4,8)==0)`
        `{`
            `break;`
        `}`

       `++driver;`
`}`
 
`if(driver<driverCount)`
`{`
    `sys->setDriver(driver);`
`}`
`else`
`{`
`// error rift not connected`
`}`
