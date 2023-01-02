게임 오브젝트는 Scene에서 모든 개체의 기본 클래스이다.

 

게임 오브젝트는 모든 개체의 기본 클래스로, 게임 오브젝트에 컴포넌트들을 추가하여, 원하는 형태의 객체를 디자인한다. 게임 오브젝트에 Canvas를 추가하여 UI(User Interface)를 구성하거나, Mesh를 추가하여 형태가 존재하는 물체를 만들거나, Script를 추가하여 동적인 움직임을 구현한다. Unity가 Component-based라고 하는 이유이기도 하다.

 

Unity는 게임 오브젝트를 기반으로 자주 사용하는 형태의 객체를 디자인하여, 제공하고 있다. 

예로, 3D Cube를 들 수 있다.

 

3D Cube를 생성하는 과정은 아래와 같다.

Empty Game Object 생성 
Mesh Filter , Mesh Renderer 추가 : Game Object → Add Component
Mesh 등록 : MeshFilter → Mesh → Cube
Material 등록 : MeshRenderer  →  Material → Default-Material
Collider 추가 : Game Object  → Add Component



2. Game Object의 생성
 

게임 오브젝트를 생성하는 방법은 아래와 같다.

 

Top Menu →  GameObject → 선택 
Scene hierarchy → + → 선택
 

3. Game Object 파괴
 

더 이상 필요하지 않은 게임 오브젝트는 Destroy() 함수를 호출해 파괴(메모리 해제)가 가능하다. 

이는 메모리를 효율적으로 관리하는 하나의 수단이다. 그러나 지속적으로 게임 오브젝트를 파괴하는 것은 성능 저하를 초래할 수 있다. 월드에서 게임 오브젝트를 파괴하는 것은 Garbage Collector( GC )을 호출하게 하기 때문이다. 

 

GC는 Heap memory area의 사용하지 않는 메모리의 처리와 해제를 관리하는 시스템이다. GC는 시스템에 의해 관리되며, 자동으로 호출된다. GC는 블록이 더 이상 사용되지 않는지 확인하기 위해 모든 현재 활성화된 참조 변수를 검색한다.

 

※ GC와 관련된 추가적인 내용은 아래 유니티 문서( 참조 )를 확인. 

 

Destroy() 호출로 인해 발생하는 성능 저하를 개선하기 위한 방법으로, 대신 게임 오브젝트의 활성화 상태를 비활성화 상태로 변경하는 방법이 있다. 비활성화 상태에서는 물리적 충돌, 업데이트의 호출 등이 발생하지 않는다. 또한, 다시 필요하다면, 게임 오브젝트를 활성화하여, 재사용할 수 있다. 게임 오브젝트를 재활용하는 방법으로 오브젝트 풀링(Object Pooling)이 있다. 

비활성화 상태는 여전히 메모리가 할당된 상태이다. 프로젝트 상황에 따라 사용할 것을 권장한다.