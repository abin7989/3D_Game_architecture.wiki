#3D게임아키텍처응용
##키보드 조작 및 게임 구성입니다.
=============================
1. 키보드 조작.
2. 게임 구성.

*1 키보드 조작은 Renderer의 update를 통해 작동합니다.  
화면에 직접적으로 렌더링 되지는 않지만 반복문을 통해 매 프레임  
작동해야하는 코드이므로 Renderer의 update함수를 통해 호출 하였습니다.  
gamecontroller클래스를 생성하였고.  
gamecontroller 클래스는 NonRenderableObject클래스를 상속 받습니다.  
gamecontroller 클래스의 gameControll함수에서 키보드 조작을 실행합니다.  
키보드 조작 방식은 엔터를 누를시 조작 및 오브젝트의 움직임이 활성화 되며  
A,D 를 통해 좌우로 움직임을 줄 수 있습니다.  
[gamecontroller.cpp 키보드 조작](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/gamecontroller.cpp#L4)  
[gamecontroller.h 인터페이스](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/gamecontroller.h#L23)  
[Renderer.cpp 인터페이스](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/Renderer.cpp#L88)  
[Renderer.h 인터페이스](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/Renderer.h#L13)  
[main update](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/main.cpp#L90)  

*2 게임 구성은 엔터를 누르면 게임이 시작 됩니다.  
특정 높이에서 큐브가 생성되며  
플레이어는 좌우 동작을 활용하여 큐브를 획득 하는 방식입니다.  
큐브와 스피어의 충돌체크는 큐브의 위치 벡터와 스피어의 위치 벡터를 제외한  
모든 조건이 동일할 때 위치 벡터를 통해 충돌 체크를 하였습니다.  
좌우 판단은 위치 벡터의 z값, 상하 판단은 위치 벡터의 y값으로 진행하였습니다.  
게임 종료는 윈도우 창 하단과 큐브가 충돌 할 시 윈도우 창이 종료되며 게임을 종료됩니다.  
[gamecontroller 게임 구성 관련](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/gamecontroller.cpp#L18)  
[objdata.h 게임 구성 관련 변수](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/objdata.h#L21)  
[objdata.cpp 게임 구성 관련 함수](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/objdata.cpp#L30)  
[sphere.h 게임 구성 관련 변수](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/sphere.h#L16)  
[sphere.cpp 게임 구성 관련 함수](https://github.com/abin7989/3D_Game_architecture/blob/9286130946e0dd8e6cfe96cb816edae394b983c6/OpenGlSample/sphere.cpp#L30)

게임 구성 및 키보드 조작 이외의 추가 기능은 구현하지 못하였습니다.  
이상으로 중간고사 과제 wiki를 마치겠습니다. 



