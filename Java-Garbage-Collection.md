# 1. 개요
Garbage collection(GC)는 Java에서 사용하지 않는 메모리를 할당 해제하는 mechanism이다. 근본적으로, GC는 모든 object를 추적해서 사용되고 있는 것을 찾고 그 외의 것을 garbage로 표시하는 것이다. Java의 GC를 자동적인 메모리 관리 방법으로 생각되는 이유는 프로그래머들이 할당 해제될 준비가 된 object를 지정할 필요가 없기 때문이다. GC는 우선 순위가 낮은 thread에 의해 실행된다. 

# 2. Object Life Cycle
Java object의 life cycle에는 3단계가 있다. 

### 1) Object creation
object를 생성하기 위해 보통 'new' keyword를 사용함
~~~java
Object obj = new Object();
~~~
object가 생성되면, 해당 object를 저장할 특정 크기의 메모리가 할당된다. 그 메모리 크기는 JVM와 architecture에 따라 다를 수 있다. 

### 2) Object in use
일정 시간 동안, application의 다른 object에 의해 사용된다. 예를 들어, 다른 object가 해당 object를 가리키는 참조를 가지고 있을 수 있다. 이렇게 사용되는 동안, object는 메모리에 있고 다른 object로의 참조를 포함할 수도 있다. 

### 3) Object destruction
GC 시스템은 object를 모니터링하고, 가능한 경우 각 object에 대한 참조의 수를 센다. 어떤 object에 대한 참조가 하나도 없을 때, 현재 실행 중인 코드에서 그 object에 접근할 방법이 하나도 없기 때문에 관련 메모리를 할당 해제하면 된다.

# 3. Garbage collection algorithms
