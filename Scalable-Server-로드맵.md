### infodesk의 역할은 [ETCD](https://github.com/coreos/etcd)로 대체한다
 - 등록된 인스턴스들의 헬스체크/부하체크 가능하다
 - 좋은 컨디션의 ec2주소를 가져올 수 있다고 한다.
 - 클라이언트에서 직접 호출하기보다는 람다등으로 infodesk 프론트 구성해서 ETCD에게 필요한 주소를 받아오는것이 좋다
 - 배그도 이거 쓴다고함

### signaling/turn 서버는 EC2 스케일링 그룹으로 스케일 in out 관리한다.
 - 스케일 in out 정책에 따라 인스턴스를 자동 관리할 수 있다.
 - 스케일 in out 될때 available/termination 이벤트를 CloudWatch에서 받을 수 있다.
 - 스케일 이벤트가 발동하면 CloudWatch에서 람다를 트리거해서 ETCD에 새로운 서버를 등록한다.

### code deploy를 통해 코드 관리한다.
 - github연동으로 EC2 스케일링 그룹에 코드를 자동 배포할 수 있다.
 - 코드 배포 before/after이벤트에 원하는 스크립트를 실행할 수 있다. 
 - 서버 실행 중단/재실행 및 ETCD의 값을 수정하여 안전한 패치를 할 수 있다.

### match 서버를 병렬로 할 필요가 있는 경우
 - aws큐 보다는 레디스를 활용해서 레디큐를 관리하는것이 좋을것 같다고하심
 - match도 signaling/turn서버와 동일하게 스케일 인아웃 관리하면됨