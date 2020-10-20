#3D게임아키텍처응용  
##Update추가, Renderer 개선 및 인터페이스화입니다.
================
1. Update추가
2. Renderer개선
3. 인터페이스화

*1 업데이트는 NonRenderableObject가 반복문에서 그려지진 않지만 사용됩니다.  
IUpdater.h, NonRenderableObject.h, Renderer.h, Renderer.cpp위주의 변경사항이 있습니다.  
-[Renderer.h 변경 사항](https://github.com/abin7989/3D_Game_architecture/blob/5e28ab2186e5183c92ab465c6eba0358a0e16686/OpenGlSample/Renderer.h#L14)  
[Renderer.cpp 변경 사항](https://github.com/abin7989/3D_Game_architecture/blob/5e28ab2186e5183c92ab465c6eba0358a0e16686/OpenGlSample/Renderer.cpp#L88)  
