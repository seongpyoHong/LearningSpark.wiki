## 2.1 스파크 기본 아키택쳐 ~ 2.9 스파크 UI
***
* 구조 
  - Driver process    
    클러스터 노드 중 하나에서 실행
    정보의 유지 관리, 사용자 프로그램이나 입력에 대한 응답, 작업과 관련된 분석, 배포 및 스케줄링 역할 수행
    Application의 수명 주기 동안 관련 정보를 모두 유지

  - 다수의 Executor  
    Driver process가 할당한 작업을 수행 -> 코드를 실행하고 진행 상황을 다시 드라이버 노드에 보고하는 두 가지 역할 수행
    
* DataFrame
  - Schema : column과 column의 타입을 정의한 목록
  - Partition : 클러스터의 물리적 머신에 존재하는 로우의 집합

* Transformation   
  - Spark의 데이터 구조는 Immutable(불변성)을 가진다. -> 데이터 구조를 변경하기 위해서는 원하는 변경 방법을 알려줘야 한다.
  - Narrow Dependency : 각 입력 파티션이 하나의 출력 파티션에만 영향 -> 자동으로 pipelining 수행
  - Wide Dependency : 하나의 입력 파티션이 여러 출력 파티션에 영향
  - Shuffle : 클러스터에서 파티션을 교환하는 작업

* Lazy Evaluation  
스파크는 특정 연산 명령이 내려진 즉시 데이터를 수정 X -> 변경 계획을 생성

* Action 
실제 연산을 수행
  - 콘솔에서 데이터를 보는 Action
  - 각 언어로 된 네이티브 객체에서 데이터를 모으는 Action
  - 출력 데이터 소스에 저장하는 Action
 
