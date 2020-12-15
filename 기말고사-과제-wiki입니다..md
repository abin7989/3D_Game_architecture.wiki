#3D게임아키텍처응용
##Scene Graph 구성 및 게임 구성입니다.
=============================
# 1. Scene Graph 구성  

 엔진 구조에서 Scene Graph를 적용하는 것으로  
상위 오브젝트의 정보를 하위 오브젝트에서 사용 가능하게 하였습니다.  
 
 Scene Graph는 Composite Pattern을 사용하여 제작 하였습니다.  
엔진에서 Composite Pattern의 Component역활은 RenderableObject가 수행하고  
Composite역활은 CompositeObj가 수행합니다.  
CompositeObj의 settransform에서 vector를 사용하여 렌더되는 오브젝트들을 받아옵니다.  
vector의 시작 지점을 사용하여 상위 노드와 하위노드를 구분 한 다음 상위 노드의 위치와 회전값을  
하위 노드로 받아 온 다음 하위 노드의 위치값과 회전값을 곱하는 방식을 사용 하였습니다.   
CompositeObj는 update template를 통해 do while문에서 동작합니다. 

# 1-1. Scene Graph 구성에 있어 부족한점  

 Scene Graph와 배열에 대한 이해도 부족으로 인하여 회전값을 정상적으로 설정하지 못하였습니다.  
또한 하나의 헤더 파일을 main에서 여러개의 동적 할당을 할 경우 각각의 오브젝트의 설정값을 정하지 못하여  
main에서 오브젝트의 transform 설정과 CompositeObj의 add를 사용 하였습니다.

# 2. 게임 구성  

 게임의 구성은 엔터를 누를시 게임이 시작되며  
특정 높이에서 큐브와 큐브의 하위 오브젝트 가 생성됩니다.  
플레이어또한 왼쪽에 하위 오브젝트가 생성 됩니다.  
플레이어와 상위 큐브의 충돌 판정은 위치 벡터를 활용하여 판정 하였습니다.  
플레이어는 wsad를 이용하여 큐브를 획득 하는 것이 목표이며 큐브가 밑 바닥과 충돌시  
윈도우 창이 종료되며 게임이 종료됩니다.  

# 2-1. 게임 구성에 있어 부족한점  

게임 구성에서 부족한 점은 게임의 구성이 중간고사의 게임구성과 같다는 점입니다.  
또한 하위 오브젝트에 작용을 구성하지 못한점이 부족한 점입니다.

# 3. 주요 변경 사항  

[CompositeObj.h를 이용한 Scene Graph구성](https://github.com/abin7989/3D_Game_architecture/blob/f4698521ce0125c069b79c403902ca75fe916a40/OpenGlSample/CompositeObj.h#L8)  
[gamecontroller.cpp를 이용한 게임 주요 기능](https://github.com/abin7989/3D_Game_architecture/blob/f4698521ce0125c069b79c403902ca75fe916a40/OpenGlSample/gamecontroller.cpp#L12)   
[UML_final](https://github.com/abin7989/3D_Game_architecture/blob/master/UML/UML_final.PNG)   
[main에서 부족한 부분입니다.](https://github.com/abin7989/3D_Game_architecture/blob/f58f3df0fc39729b5911794b938ac6576a11ff1c/OpenGlSample/main.cpp#L78)



