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
object 생성은 작성한 코드에 의해 실행된다. java 개발자는 메모리를 할당 해제하거나 object에 대한 참조를 해제할 필요가 없다. 이러한 것들은 JVM level에서 garbage collector에 의해 실행된다. java에서는 이러한 동작을 위해 알고리즘을 꾸준히 개선해왔고 다음은 그 알고리즘들을 설명한 것이다.

### 1) Reference counting mechanism
이 알고리즘은 java 최초 버전에 있던 굉장히 오래된 mechanism이다. 여기서 각 object는 다른 object들이나 스택에서 자신을 가리키는 pointer의 수를 유지한다. 새로운 object가 이를 참조할 때마다 그 카운트는 증가하고 반대로 참조를 잃을 때마다 그 카운트는 감소한다. 카운트 값이 0에 도달하면, garbage collector에 의해 할당 해제된다.

이 알고리즘의 가장 큰 장점은 새로운 object를 메모리에 할당할 때 간단한 작업만 해주면 된다는 것이다. 하지만 A object가 B object를 참조하고 B object가 A object를 참조하는 cyclic reference가 발생하면 해당 카운트 값이 절대 0이 되지 않기 때문에 GC에 의해 할당 해제될 수 없다는 심각한 문제가 있다.

### 2) Mark and sweep mechanism
이 알고리즘은 처음으로 도입된 것으로 기본적인 알고리즘이다. 다음 두 단계에 걸쳐 실행된다.
1. 아직 살아있는 object를 표시하기
2. 접근할 수 없는 object를 제거하기

먼저, GC가 몇몇 특정 object들을 Garbage Collection Roots로 정한다. 지역 변수, 현재 실행되고 있는 method의 parameter, 실행 중인 thread, load된 class의 static field 등을 Garbage Collection Roots로 정한다. 이제 GC는 전체 object graph를 순회하는데 이미 정한 해당 root에서 시작해서 그 root가 참조하는 다른 object들을 따라간다. GC가 방문하는 모든 object는 살아있는 것으로 표시된다.

**application thread는 살아있는 것으로 표시될 때 중지해야 하는데 이는 계속 변하면 그래프에서 순회할 수 없기 때문이다. 이를 Stop the World pause라고 한다.**

두 번째 단계는, 메모리를 확보하기 위해 사용하지 않는 object를 제거하는 것이다. 이는 다음과 같은 다양한 방법으로 가능하다. 다만, mark-sweep에서 참조되지 않는 object를 바로 제거하는 것은 아니다. 대신, 사용 가능한 메모리를 모두 소모할 때까지 기다렸다가 GC 작업을 수행한다.

* Normal deletion - 참조되지 않는 object를 제거하고 참조되는 object와 pointer는 남겨둔다. 메모리 allocator(일종의 hashtable)은 확보된 메모리 공간(새로운 object가 할당될 수 있는) block에 대한 참조를 가지고 있는다. 이는 mark-sweep 알고리즘으로도 불린다.

![normal deletion - mark and sweep](https://user-images.githubusercontent.com/41356074/97083383-8df58180-164a-11eb-8d41-185bf459f176.jpg)

* Deletion with compacting - 사용되지 않는 object를 제거하는 것만으로는 효율성을 기대하기 어렵다. 확보된 메모리 block들이 흩어져 있어서, 메모리를 많이 차지하는 object를 생성하고자 할 때 OutOfMemoryError가 발생할 수 있기 때문이다. 이러한 문제를 해결하기 위해, 참조되지 않는 object를 삭제한 후에 참조되는 object들에 대해 압축이 수행된다. 여기서 압축이라는 것은 참조되고 있는 object들을 메모리 내에서 한 군데로 모으는 작업을 말한다. 이를 통해 새로운 메모리 할당을 쉽고 빠르게 수행할 수 있다. 이는 mark-sweep-compact 알고리즘으로도 불린다.

![deletion with compacting](https://user-images.githubusercontent.com/41356074/97083462-4c190b00-164b-11eb-9da7-2b6859528742.jpg)

* Deletion with copying - 모든 살아있는 object들을 재배치 한다는 점에서 mark and compacting 알고리즘과 매우 유사하다. 전체 heap을 두 semi-space로 나눈다. 오직 하나의 semi-space만 이용하기 때문에 새로 생성된 object들은 그 semi-space에만 할당된다. GC가 실행되면서 참조되지 않는 object들은 제거하고 live object들은 반대편 semi-space으로 복사한다. 이는 compaction을 필요로 하지 않는다는 것과 live object만 다룰 수 있다는 점이 장점이다. 그러나 메모리의 반만 사용 가능하고 semi-space로 전환하는 동안 stop the world를 필요로 한다는 점이 단점이다. 이는 mark-copy 알고리즘으로도 불린다.

![deletion with copying](https://user-images.githubusercontent.com/41356074/97083579-eaa56c00-164b-11eb-9134-c20ec8ae9c35.jpg)

### 3) Generational stop and copy
이 기법에서는 메모리를 세 개의 semi-space으로 나눈다. 각각을 young generation, old generation, permanent generation이라고 부른다. 대부분의 object들은 먼저 young generation에 할당된다. old generation에는 young generation에서의 GC 과정 이후에도 살아남은 object들이나 이곳으로 바로 할당된 몇몇 큰 object들이 있다. permanent generation에는 GC가 관리하기 편리할 것이라고 JVM이 판단한 object들을 가지고 있는다.(예를 들면 class나 method를 묘사하는 object나 class, method 그 자체)

일반적으로, young generation에서 garbage collection이 먼저 수행되고, 여기서 살아남은 것들이 old generation으로 옮겨진다. older generation들에서는 garbage collection이 덜 일어난다. 이는 그것들이 오래 살아있을 가능성이 높기 때문이다. 각 generation들은 따로 압축 과정을 거친다.

이러한 기법의 가장 큰 장점은 younger generation에서 죽은 object들을 전체 메모리를 스캔하지 않고도 더 빠르게 처리할 수 있다는 점이다. older generation에 들어간 object들은 일단 더 오래 참조될 것이라는 가정 하에 덜 자주 garbage collection이 발생한다. 단점은 메모리 영역을 모아야 한다는 것과 GC가 full scan을 할 때 stop the world를 실행해야 한다는 것이다.

### 4) Concurrent mark sweep(CMS) garbage collection
CMS garbage collection은 mark-sweep method의 개선된 버전이다. 여러 thread가 heap 메모리를 스캔해서 더 빠르게 수행되어 성능 향상을 도모한다. 대부분의 garbage collection 작업을 concurrently 하게 수행함으로써 pause를 최소화하려고 한다. young generation에서는 병렬적인 stop-the-world mark-copy 알고리즘을 사용하고 old generation에서는 CMS 알고리즘을 사용한다.

### 5) Serial garbage collection 
young generation에서는 mark-copy를, old generation에서는 mark-sweep-compact를 사용한다. 이는 single thread가 작업하고 해당 작업이 완료되기 전까지는 다른 모든 thread들을 중단시킨다. 이러한 특성 때문에 아주 작은 프로그램에서만 사용 가능하다.

### 6) Parallel garbage collection
serial GC와 비슷하게, young generation에서는 mark-copy를, old generation에서는 mark-sweep-compact를 사용한다. 여러 개의 concurrent thread를 사용해서 해당 작업을 수행하고 다음 option을 통해 thread 수를 조절할 수도 있다. 이 방법은 multi-core machine에 적합하고 이를 통해 GC cycle 시간이 상당히 줄어들었다.

~~~
-XX:ParallelGCThreads=N
~~~

### 7) G1 garbage collection
java 8까지는 parallel GC가 기본 garbage collector였다. Java 9에서는 G1 GC가 기본이다. G1 collector는 parallel, concurrent하고, low-pause garbage collector이다. 

이 기법에서는 메모리 heap을 여러 개(주로 2048개)의 작은 지역으로 나누는 것으로 시작한다. 각 지역은 young generation(그걸 또 eden region, survivor region으로 나눔)과 old generation으로 표시된다. 이를 통해 GC는 전체 heap을 모으는 대신, 각각에 점진적으로 접근할 수가 있다. 이는 한 번에 오직 일부 지역만을 다룬다는 것을 의미한다.

![memory regions marked - G1](https://user-images.githubusercontent.com/41356074/97084634-5dfeac00-1653-11eb-9463-cb485b9ba6bb.jpg)

G1은 각 지역이 포함하는 살아있는 data의 양을 추적한다. 이 정보를 통해 garbage를 가장 많이 포함한 지역을 결정하고 여기서 먼저 gc를 수행한다. 이 때문에 이 기법을 garbage-first collection이라고 부르는 것이다.

다른 알고리즘들처럼, stop-the-world를 이용해야만 압축이 가능하다. 그러나 설계 목표에 맞게, 성능 목표를 설정할 수가 있다. pause 시간을 정하면, G1 GC는 높은 확률로 이 조건을 충족하기 위해 최선을 다한다. 


