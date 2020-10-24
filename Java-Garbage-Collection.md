# 1. 개요
Garbage collection(GC)는 Java에서 사용하지 않는 메모리를 할당 해제하는 mechanism이다. 근본적으로, GC는 모든 object를 추적해서 사용되고 있는 것을 찾고 그 외의 것을 garbage로 표시하는 것이다. Java의 GC를 자동적인 메모리 관리 방법으로 생각되는 이유는 프로그래머들이 할당 해제될 준비가 된 object를 지정할 필요가 없기 때문이다. GC는 우선 순위가 낮은 thread에 의해 실행된다. 

### 1) stop-the-world란?
stop-the-world란, GC을 실행하기 위해 JVM이 application 실행을 멈추는 것이다. stop-the-world가 발생하면 GC를 실행하는 thread를 제외한 나머지 thread는 모두 작업을 멈춘다. GC 작업을 완료한 이후에야 중단했던 작업을 다시 시작한다. 어떤 GC 알고리즘을 사용하더라도 stop-the-world는 발생한다. 대개의 경우 GC 튜닝이란 이 stop-the-world 시간을 줄이는 것이다.

### 2) weak generational hypothesis
garbage collector가 기반으로 하는 두 가지 가설
* 대부분의 object는 금방 접근 불가능 상태(unreachable)가 된다.
* 오래된 object에서 젊은 object로의 참조는 아주 적게 존재한다.

이러한 가설의 장점을 최대한 살리기 위해서 HotSpot VM에서는 크게 2개로 물리적 공간을 나누었다. 둘로 나눈 공간이 Young 영역과 Old 영역이다.

* Young 영역(Yong Generation 영역): 새롭게 생성한 객체의 대부분이 여기에 위치한다. 대부분의 객체가 금방 접근 불가능 상태가 되기 때문에 매우 많은 객체가 Young 영역에 생성되었다가 사라진다. 이 영역에서 객체가 사라질 때 Minor GC가 발생한다고 말한다.
* Old 영역(Old Generation 영역): 접근 불가능 상태로 되지 않아 Young 영역에서 살아남은 객체가 여기로 복사된다. 대부분 Young 영역보다 크게 할당하며, 크기가 큰 만큼 Young 영역보다 GC는 적게 발생한다. 이 영역에서 객체가 사라질 때 Major GC(혹은 Full GC)가 발생한다고 말한다.

영역 별 데이터 흐름을 그림으로 살펴보면 다음과 같다.

![gc 영역 및 데이터 흐름도](https://user-images.githubusercontent.com/41356074/97085247-4d503500-1657-11eb-9435-ca14ef5a257d.jpg)

위 그림의 Permanent Generation 영역(이하 Perm 영역)은 Method Area라고도 한다. 객체나 억류(intern)된 문자열 정보를 저장하는 곳이며, Old 영역에서 살아남은 객체가 영원히 남아 있는 곳은 절대 아니다. 이 영역에서 GC가 발생할 수도 있는데, 여기서 GC가 발생해도 Major GC의 횟수에 포함된다.

그렇다면 "Old 영역에 있는 객체가 Young 영역의 객체를 참조하는 경우가 있을 때에는 어떻게 처리될까?"라고 궁금해 하는 분도 더러 있을 것이다. 이러한 경우를 처리하기 위해서 Old 영역에는 512바이트의 덩어리(chunk)로 되어 있는 카드 테이블(card table)이 존재한다.

카드 테이블에는 Old 영역에 있는 객체가 Young 영역의 객체를 참조할 때마다 정보가 표시된다. Young 영역의 GC를 실행할 때에는 Old 영역에 있는 모든 객체의 참조를 확인하지 않고, 이 카드 테이블만 뒤져서 GC 대상인지 식별한다.

![카드 테이블 구조](https://user-images.githubusercontent.com/41356074/97085267-753f9880-1657-11eb-8d28-f0858732d13f.jpg)

카드 테이블은 write barrier를 사용하여 관리한다. write barrier는 Minor GC를 빠르게 할 수 있도록 하는 장치이다. write barrirer때문에 약간의 overhead는 발생하지만 전반적인 GC 시간은 줄어들게 된다.

### 3) Young 영역의 구성
GC를 이해하기 위해서 객체가 제일 먼저 생성되는 Young 영역부터 알아보자. Young 영역은 3개의 영역으로 나뉜다.
* Eden 영역
* Survivor 영역 2개

Survivor 영역이 2개이기 때문에 총 3개의 영역으로 나뉘는 것이다. 각 영역의 처리 절차를 순서에 따라서 기술하면 다음과 같다.
1. 새로 생성한 대부분의 객체는 Eden 영역에 위치한다.
2. Eden 영역에서 GC가 한 번 발생한 후 살아남은 객체는 Survivor 영역 중 하나로 이동된다.
3. Eden 영역에서 GC가 발생하면 이미 살아남은 객체가 존재하는 Survivor 영역으로 객체가 계속 쌓인다.
4. 하나의 Survivor 영역이 가득 차게 되면 그 중에서 살아남은 객체를 다른 Survivor 영역으로 이동한다. 그리고 가득 찬 Survivor 영역은 아무 데이터도 없는 상태로 된다.
5. 이 과정을 반복하다가 계속해서 살아남아 있는 객체는 Old 영역으로 이동하게 된다.

참고로, HotSpot VM에서는 보다 빠른 메모리 할당을 위해서 두 가지 기술을 사용한다. 하나는 bump-the-pointer라는 기술이며, 다른 하나는 TLABs(Thread-Local Allocation Buffers)라는 기술이다.

bump-the-pointer는 Eden 영역에 할당된 마지막 객체를 추적한다. 마지막 객체는 Eden 영역의 맨 위(top)에 있다. 그리고 그 다음에 생성되는 객체가 있으면, 해당 객체의 크기가 Eden 영역에 넣기 적당한지만 확인한다. 만약 해당 객체의 크기가 적당하다고 판정되면 Eden 영역에 넣게 되고, 새로 생성된 객체가 맨 위에 있게 된다. 따라서, 새로운 객체를 생성할 때 마지막에 추가된 객체만 점검하면 되므로 매우 빠르게 메모리 할당이 이루어진다.

그러나 멀티 스레드 환경을 고려하면 이야기가 달라진다. Thread-Safe하기 위해서 만약 여러 스레드에서 사용하는 객체를 Eden 영역에 저장하려면 락(lock)이 발생할 수 밖에 없고, lock-contention 때문에 성능은 매우 떨어지게 될 것이다. HotSpot VM에서 이를 해결한 것이 TLABs이다.

각각의 스레드가 각각의 몫에 해당하는 Eden 영역의 작은 덩어리를 가질 수 있도록 하는 것이다. 각 쓰레드에는 자기가 갖고 있는 TLAB에만 접근할 수 있기 때문에, bump-the-pointer라는 기술을 사용하더라도 아무런 락이 없이 메모리 할당이 가능하다.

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

# 3. Reachability
Java GC는 객체가 garbage인지 판별하기 위해서 reachability라는 개념을 사용한다. 어떤 객체에 유효한 참조가 있으면 'reachable'로, 없으면 'unreachable'로 구별하고, unreachable 객체를 garbage로 간주해 GC를 수행한다. 한 객체는 여러 다른 객체를 참조하고, 참조된 다른 객체들도 마찬가지로 또 다른 객체들을 참조할 수 있으므로 객체들은 참조 사슬을 이룬다. 이런 상황에서 유효한 참조 여부를 파악하려면 항상 유효한 최초의 참조가 있어야 하는데 이를 객체 참조의 root set이라고 한다.

JVM에서 메모리 영역인 런타임 데이터 영역(runtime data area)의 구조를 그림으로 그리면 다음과 같다.

![runtime data region](https://user-images.githubusercontent.com/41356074/97084911-0f521180-1655-11eb-9d71-904bbeb00462.jpg)

런타임 데이터 영역은 위와 같이 thread가 차지하는 영역들과, 객체를 생성 및 보관하는 하나의 큰 heap, class 정보가 차지하는 영역인 method 영역, 크게 세 부분으로 나눌 수 있다. 위 그림에서 객체에 대한 참조는 화살표로 표시되어 있다.

heap에 있는 객체들에 대한 참조는 다음 4가지 종류 중 하나이다.

* heap 내의 다른 object에 의한 참조
* java stack, 즉 java method 실행 시에 사용하는 지역 변수와 parameter들에 의한 참조
* native stack, 즉 JNI에 의해 생성된 object에 대한 참조
* method 영역의 static 변수에 의한 참조

이들 중 heap 내의 다른 object에 의한 참조를 제외한 나머지 3개가 root set이므로, reachability를 판가름하는 기준이 된다.

![reachable 객체와 unreachable 객체](https://user-images.githubusercontent.com/41356074/97085001-94d5c180-1655-11eb-9e06-b70f3a9f8d07.jpg)

위 그림에서 보듯, root set으로부터 시작한 참조 사슬에 속한 객체들은 reachable 객체이고, 이 참조 사슬과 무관한 객체들이 unreachable 객체로 GC 대상이다. 오른쪽 아래 객체처럼 reachable 객체를 참조하더라도, 다른 reachable 객체가 이 객체를 참조하지 않는다면 이 객체는 unreachable 객체이다.


# 4. Garbage collection algorithms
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

## Old 영역에 대한 GC
Old 영역은 기본적으로 데이터가 가득 차면 GC를 실행한다. GC 방식에 따라서 처리 절차가 달라지므로, 어떤 GC 방식이 있는지 살펴보면 이해가 쉬울 것이다. GC 방식은 JDK 7을 기준으로 5가지 방식이 있다.
* Serial GC
* Parallel GC
* Parallel Old GC
* Concurrent mark-sweep GC
* G1 GC

### 1) Serial garbage collection 
young generation에서는 mark-copy를, old generation에서는 mark-sweep-compact를 사용한다. 이는 single thread가 작업하고 해당 작업이 완료되기 전까지는 다른 모든 thread들을 중단한다. 이러한 특성 때문에 적은 메모리와 CPU 코어 개수가 적을 때 적합한 방식이다.

### 2) Parallel garbage collection
serial GC와 비슷하게, young generation에서는 mark-copy를, old generation에서는 mark-sweep-compact를 사용한다. 여러 개의 concurrent thread를 사용해서 해당 작업을 수행하고 다음 option을 통해 thread 수를 조절할 수도 있다. 이 방법은 multi-core machine에 적합하고 이를 통해 GC cycle 시간이 상당히 줄어들었다.

~~~
-XX:ParallelGCThreads=N
~~~

### 3) Parallel Old GC
Parallel Old GC는 JDK 5 update 6부터 제공한 GC 방식이다. 앞서 설명한 Parallel GC와 비교하여 Old 영역의 GC 알고리즘만 다르다. 이 방식은 Mark-Summary-Compaction 단계를 거친다. Summary 단계는 앞서 GC를 수행한 영역에 대해서 별도로 살아 있는 객체를 식별한다는 점에서 Mark-Sweep-Compaction 알고리즘의 Sweep 단계와 다르며, 약간 더 복잡한 단계를 거친다.

### 4) Concurrent mark sweep(CMS) garbage collection
![CMS GC](https://user-images.githubusercontent.com/41356074/97085557-22ff7700-1659-11eb-8a02-88d5f6c7c821.jpg)

초기 Initial Mark 단계에서는 클래스 로더에서 가장 가까운 객체 중 살아 있는 객체만 찾는 것으로 끝낸다. 따라서, 멈추는 시간은 매우 짧다. 그리고 Concurrent Mark 단계에서는 방금 살아있다고 확인한 객체에서 참조하고 있는 객체들을 따라가면서 확인한다. 이 단계의 특징은 다른 스레드가 실행 중인 상태에서 동시에 진행된다는 것이다.

그 다음 Remark 단계에서는 Concurrent Mark 단계에서 새로 추가되거나 참조가 끊긴 객체를 확인한다. 마지막으로 Concurrent Sweep 단계에서는 쓰레기를 정리하는 작업을 실행한다. 이 작업도 다른 스레드가 실행되고 있는 상황에서 진행한다.

이러한 단계로 진행되는 GC 방식이기 때문에 stop-the-world 시간이 매우 짧다. 모든 애플리케이션의 응답 속도가 매우 중요할 때 CMS GC를 사용하며, Low Latency GC라고도 부른다. 그런데 CMS GC는 stop-the-world 시간이 짧다는 장점에 반해 다음과 같은 단점이 존재한다.

* 다른 GC 방식보다 메모리와 CPU를 더 많이 사용한다.
* Compaction 단계가 기본적으로 제공되지 않는다.

따라서, CMS GC를 사용할 때에는 신중히 검토한 후에 사용해야 한다. 그리고 조각난 메모리가 많아 Compaction 작업을 실행하면 다른 GC 방식의 stop-the-world 시간보다 stop-the-world 시간이 더 길기 때문에 Compaction 작업이 얼마나 자주, 오랫동안 수행되는지 확인해야 한다.

### 5) G1 garbage collection
java 8까지는 parallel GC가 기본 garbage collector였다. Java 9에서는 G1 GC가 기본이다. G1 collector는 parallel, concurrent하고, low-pause garbage collector이다. 

이 기법에서는 메모리 heap을 여러 개(주로 2048개)의 작은 지역으로 나누는 것으로 시작한다. 각 지역은 young generation(그걸 또 eden region, survivor region으로 나눔)과 old generation으로 표시된다. 이를 통해 GC는 전체 heap을 모으는 대신, 각각에 점진적으로 접근할 수가 있다. 이는 한 번에 오직 일부 지역만을 다룬다는 것을 의미한다.

![memory regions marked - G1](https://user-images.githubusercontent.com/41356074/97084634-5dfeac00-1653-11eb-9463-cb485b9ba6bb.jpg)

다음 그림에서 보다시피, G1 GC는 바둑판의 각 영역에 객체를 할당하고 GC를 실행한다. 그러다가, 해당 영역이 꽉 차면 다른 영역에서 객체를 할당하고 GC를 실행한다. 즉, 지금까지 설명한 Young의 세가지 영역에서 데이터가 Old 영역으로 이동하는 단계가 사라진 GC 방식이라고 이해하면 된다. G1 GC는 장기적으로 말도 많고 탈도 많은 CMS GC를 대체하기 위해서 만들어 졌다.

G1 GC의 가장 큰 장점은 성능이다. 지금까지 설명한 어떤 GC 방식보다도 빠르다. 그러나 다른 알고리즘들처럼, stop-the-world를 이용해야만 압축이 가능하다. 



### 출처
* https://howtodoinjava.com/java/garbage-collection/all-garbage-collection-algorithms/
* https://d2.naver.com/helloworld/329631
* https://d2.naver.com/helloworld/1329