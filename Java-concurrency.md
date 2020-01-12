# 1. Synchronization
### 1) thread interference
~~~java  
class Counter {
    private int c = 0;

    public void increment() {
        c++;
    }

    public void decrement() {
        c--;
    }

    public int value() {
        return c;
    }

}
~~~
위의 increment() method는 다음 3단계로 작동함
1. c의 현재 값 확인
2. 그 값에 +1
3. c에 결과 값 저장 
 
그런데 Thread A가 increment()를 실행하고 Thread B가 decrement()를 실행하는 경우, 다음과 같은 interleaving 발생 가능
1. Thread A: Retrieve c.
2. Thread B: Retrieve c.
3. Thread A: Increment retrieved value; result is 1.
4. Thread B: Decrement retrieved value; result is -1.
5. Thread A: Store result in c; c is now 1.
6. Thread B: Store result in c; c is now -1.  

위의 예시처럼 결과 값 c가 어떤 값을 가지게 될지 예상할 수 없고 이러한 문제를 thread interference라고 함
### 2) Memory consistency errors
#### 개념
memory consistency error는 서로 다른 thread가 같은 data에 대해 inconsistent view를 가지게 되는 것. 이를 이해하기 위해 가장 중요한 개념은 happen-before relationship
~~~java
int counter = 0;
counter++; // thread A
System.out.println(counter); // thread B
~~~
위의 예시에서 변수 counter는 thread A, B에 의해 공유됨. 만약 아래의 두 문장이 같은 thread에 의해 실행되었다면, 1이 출력되었겠지만, 서로 다른 thread에 의해 실행되는 경우, 0이 출력될지 1이 출력될지 확실하게 알 수 없음
#### 원리
multi-thread 환경에서 non-volatile 변수에 대한 작업은 성능상의 이유로 CPU cache를 사용함. 위의 예시에서 counter 변수에 volatile keyword가 없기 때문에 counter 변수가 언제 CPU cache에서 main memory로 쓰일지 알 수 없기 때문에 CPU cache의 counter 변수와 main memory의 counter 변수가 서로 다른 값을 가질 수 있는 것 
#### happens-before relationship 예시
- 어떤 명령문이 Thread.start를 호출하면, 그 명령문과 happens-before 관계를 가지고 있던 모든 명령문들이 새로운 thread에 의해 실행되는 모든 명령문들과 happens-before 관계를 가지게 됨
- 어떤 thread가 종료되고 다른 thread의 Thread.join이 return 되도록 하면, 종료된 thread에 의해 실행된 모든 명령문들이 join 이후의 모든 명령문들에 대해 happens-before 관계를 가지게 됨
### 3) synchronized methods
~~~java
public class SynchronizedCounter {
    private int c = 0;

    public synchronized void increment() {
        c++;
    }

    public synchronized void decrement() {
        c--;
    }

    public synchronized int value() {
        return c;
    }
}
~~~
count가 SynchronizedCounter의 instance라면, 위의 method들을 synchronized로 만드는 것은 다음의 2가지 효과를 가짐
1. 같은 object에 대해 synchronized method를 동시에 호출하는 것은 불가능 
2. synchronized method에서 빠져나오면, 같은 객체에 대해 synchronized method를 호출한 다음 명령문에 대해 happen-before 관계를 자동으로 만들어 줌. 즉, object의 state 변화를 다른 모든 thread가 감지 가능  

synchronized method는 thread interference나 memory consistency error를 막는 간단한 방법이지만 liveness와 관련된 문제가 있음
### 4) Atomic access
#### 개념
프로그래밍에서, atomic action이란 중간에 멈출 수 없는 action으로 nothing or all인 것을 말함. 앞선 예시에서 확인했듯이, C++라는 간단한 expression도 3가지의 단계로 분해할 수 있었기 때문에 atomic action이라고 할 수 없음 
#### 예시
- reference variable 또는 primitive variable(단, long, double 제외)에 대한 read/write
- volatile variable에 대한 read/write  
atomic action이 interleave 될 수는 없기 때문에 thread interference에 대한 걱정은 없지만, memory consistency error는 여전히 발생 가능함  
#### volatile 변수 사용
한 thread가 volatile 변수를 수정할 때, 이 변수만이 main memory로 저장되는 것이 아니라, 이 thread가 volatile 변수를 수정하기 전에 수정한 모든 변수를 함께 main memory에 저장. 그리고 thread가 volatile 변수를 main memory에서 읽어들일 때, volatile 변수를 수정하면서 main memory로 함께 저장된 다른 모든 변수들도 main memory로부터 읽어들임  
그러나 volatile 변수는 제한적으로 사용되어야 함. 두 thread가 공유되는 변수에 대해 read/write를 모두 실행할 때, main memory에 변화를 저장하기 전에 다른 thread가 접근해 값을 write할 수 있기 때문. 따라서 volatile은 공유되는 변수에 대해 한 thread만 read/write를 하고 나머지 thread들은 read만을 할 때 동기화를 보장
# 2. Liveness
concurrent application의 적시에 실행되는 능력을 liveness라고 함
### 1) Deadlock
둘 이상의 thread가 서로를 기다리면서 영원히 block된 상황
~~~java
public class TreeNode {
 
  TreeNode parent   = null;  
  List     children = new ArrayList();

  public synchronized void addChild(TreeNode child){
    if(!this.children.contains(child)) {
      this.children.add(child);
      child.setParentOnly(this);
    }
  }
  
  public synchronized void addChildOnly(TreeNode child){
    if(!this.children.contains(child){
      this.children.add(child);
    }
  }
  
  public synchronized void setParent(TreeNode parent){
    this.parent = parent;
    parent.addChildOnly(this);
  }

  public synchronized void setParentOnly(TreeNode parent){
    this.parent = parent;
  }
}
~~~
위의 예시에서 thread A가 parent.addChild(child) method를, Thread B는 child.setParent(parent) method를 각각 동시에 같은 parent와 child instance에 호출한다면, deadlock 발생 가능. 다음은 deadlock 발생 과정
1. 먼저 Thread A가 parent.addChild(child)를 호출하면, addChild()는 동기화된 method이기 때문에 Thread A는 parent 객체에 lock을 검
2. Thread B가 child.setParent(parent)를 호출하면, setParent()도 동기화된 method이기 때문에 Thread B는 child 객체에 lock을 검
3. Thread A가 child.setParentOnly() method를 호출하는데 child 객체가 Thread B에 의해 lock이 걸려서 Thread A는 blocked 상태가 됨
4. 마찬가지로 Thread B도 blocked 상태가 됨  

### 2) Deadlock 방지
#### lock 정렬
모든 lock이 항상 같은 순서로 획득된다는 보장이 있으면 deadlock이 발생할 수 없다는 점에서 착안한 개념
~~~
Thread 1:

  lock A 
  lock B

Thread 2:

   wait for A
   lock C (when A locked)

Thread 3:

   wait for A
   wait for B
   wait for C
~~~
위의 예시에서 thread 2, thread 3은 먼저 A의 lock을 획득해야 C의 lock을 획들할 수 있음. thread 1이 A의 lock을 가지고 있기 때문에 thread 2, thread 3은 일단 A의 lock이 풀릴 때까지 기다려야 하고, B나 C의 lock을 시도하기 전에 반드시 A의 lock을 계속 시도하게 됨
#### lock timeout
thread가 lock을 획득하기 위해 기다리는 시간을 미리 정해놓고, 그 시간 내에 lock을 획득하지 못하면, 자신이 가진 모든 lock을 해제하고 일정 시간 기다린 후 다시 lock 시도
~~~ 
Thread 1 locks A
Thread 2 locks B

Thread 1 attempts to lock B but is blocked
Thread 2 attempts to lock A but is blocked

Thread 1's lock attempt on B times out
Thread 1 backs up and releases A as well
Thread 1 waits randomly (e.g. 257 millis) before retrying.

Thread 2's lock attempt on A times out
Thread 2 backs up and releases B as well
Thread 2 waits randomly (e.g. 43 millis) before retrying
~~~
위의 예시에서 Thread 2는 Thread 1보다 약 200millis 정도 먼저 lock 획득. Thread 1은 Thread 2의 작업이 끝나면 lock 획득. lock timeout은 꼭 deadlock에 대해서만 적용되는 것은 아니고 단순히 작업을 처리하기 위해 lock을 오래 잡고 있으면 적용 가능
#### deadlock 감지
lock data structure 활용하는 방식으로 다음은 작동 과정
1. 어떤 thread가 lock을 요청했는데 이 요청이 거부되면, deadlock을 확인하기 위해 lock graph를 가로지르며 체크
2. deadlock이 감지되면, 모든 lock을 해체 및 백업하고 무작위 시간을 대기한 뒤 재시도
3. 이때, 여러 thread가 동시에 같은 lock을 요청하면 다시 deadlock이 발생하니까 우선순위에 따라 일부 thread만 백업을 하도록 하기도 함
### 3) Starvation and livelock
#### starvation
어떤 thread가 공유 자원에 대해 정상적인 접근을 할 수 없는 상황으로, 이는 공유자원이 'greedy' thread에 의해 오랜 기간 사용 불가능할 때 발생
#### livelock
thread A는 다른 thread B의 action에 대한 응답으로서 동작. 그런데 만약 thread B는 thread A의 action에 대한 응답으로 동작한다면, deadlock처럼 진전이 불가능. 그렇지만 deadlock과는 달리, thread가 block 된 것은 아님

# 3. java memory model
### 1) 내부 구조
- 기본형 지역변수는 thread stack에 저장
- 객체를 참조하는 지역변수의 경우 변수는 thread stack에 저장되지만 객체는 heap 영역에 저장 
- 객체는 method를 가질 수 있고 그 method가 지역변수를 가질 수 있는데, 그 지역변수 또한 thread stack에 저장
- 객체의 멤버 변수는 객체와 함께 heap에 저장
- static 변수 또한 class의 정의와 함께 heap에 저장  
![java memory model](https://user-images.githubusercontent.com/41356074/72215795-7cc80200-355b-11ea-975f-87fe5c48c129.png)
### 2) 예시
- 두 thread의 지역변수 local variable2는 heap에 위치한 객체 Object3를 가리킴. 이 두 thread는 하나의 객체를 가리키는 서로 다른 지역변수를 가짐
- 두 thread에 의해 공유된 객체 Object3은 다른 객체 Object2, Object4로의 참조를 가지고 있음. 객체가 heap 영역에서 다른 객체를 참조하고 있으니 이 참조를 지닌 변수는 당연히 멤버 변수
- 각 thread의 methodTwo()의 local variable1은 각각 Object1, Object5를 참조하고 있음  
![java memory model](https://user-images.githubusercontent.com/41356074/72215886-c36a2c00-355c-11ea-8783-f083b4b4a705.png)
- 아래 예시에서 2개의 thread가 run()을 실행하면 위의 diagram 구현
- methodOne()의 localVariable1은 각 thread stack에 개별적으로 위치. 한 thread에서 이 변수를 변경해도 다른 thread는 모름
- methodOne()의 localVariable2 또한 각 thread stack에 개별적으로 위치하지만 heap에 위치한 같은 객체를 참조. localVariable2는 MysharedObject의 static 변수를 통해 instance 참조. 그런데 static 변수는 JVM의 heap 영역에 하나만 존재 가능하기 때문에 두 thread가 각각 가진 localVariable2는 같은 instance를 참조하게 되는 것
- methodTwo()의 지역변수 localVariable1은 Integer 타입의 참조 변수이고, methodTwo()는 이 변수에 Integer instance를 세팅함. localVariable1의 참조는 thread가 methodTwo()를 호출할 때마다 새로 생성되기 때문에 앞의 Object2, Object4는 각각 heap에 저장되지만, methodTwo()의 localVariable1은 methodTwo()가 실행될 때마다 서로 개별적인 Integer instance가 생성되는 것
~~~java
public class MyRunnable implements Runnable() {

    public void run() {
        methodOne();
    }

    public void methodOne() {
        int localVariable1 = 45;

        MySharedObject localVariable2 = MySharedObject.sharedInstance;

        //... do more with local variables.

        methodTwo();
    }

    public void methodTwo() {
        Integer localVariable1 = new Integer(99);

        //... do more with local variable.
    }
}
public class MySharedObject {

    //static variable pointing to instance of MySharedObject

    public static final MySharedObject sharedInstance = new MySharedObject();


    //member variables pointing to two objects on the heap

    public Integer object2 = new Integer(22);
    public Integer object4 = new Integer(44);

    public long member1 = 12345;
    public long member1 = 67890;
}
~~~
# 4. ThreadLocal
### 1) 개념
java ThreadLocal class는 단 하나의 thread에 의해 읽고 쓰일 수 있는 변수를 생성할 수 있도록 함. 때문에 만일 두 thread가 같은 코드를 실행하고 이 코드가 하나의 ThreadLocal 변수를 참조하더라도 두 thread는 서로의 ThreadLocal 변수에 접근할 수 없음
### 2) 사용법
각 thread는 한 번씩만 ThreadLocal 객체를 생성할 수 있음
#### 생성
~~~java
private ThreadLocal myThreadLocal = new ThreadLocal();
~~~
#### 값 저장
~~~java
myThreadLocal.set("A thread local value");
~~~
#### 값 반환
~~~java
String threadLocalValue = (String) myThreadLocal.get();
~~~
#### 초기화
ThreadLocal의 initialValue()를 overriding함으로써 ThreadLocal 초기 값 설정 가능. 아래 코드를 사용하는 모든 thread들은 set()으로 값을 설정하지 않아도 get()을 호출하면 다음의 초기 값 확인 가능
~~~java
private ThreadLocal myThreadLocal = new ThreadLocal<String>() {
    @Override protected String initialValue() {
        return "This is the initial value";
    }
};  
~~~
### 3) 예시
Runnable instance인 MyRunnable class의 instance를 하나 생성하여 2개의 thread에게 전달. 각 thread는 run() method를 호출하고 ThreadLocal instance에 서로 다른 값을 설정함. 만약 여기서 ThreadLocal 객체가 아니고 set() method가 동기화되어 있다면, 두 번째 thread 값이 첫 번째 thread 값을 덮어썼을 것. 그러나 여기서는 ThreadLocal이기 때문에 서로 다른 값을 가짐
~~~java
public class ThreadLocalExample {


    public static class MyRunnable implements Runnable {

        private ThreadLocal<Integer> threadLocal =
               new ThreadLocal<Integer>();

        @Override
        public void run() {
            threadLocal.set( (int) (Math.random() * 100D) );
    
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
    
            System.out.println(threadLocal.get());
        }
    }


    public static void main(String[] args) {
        MyRunnable sharedRunnableInstance = new MyRunnable();

        Thread thread1 = new Thread(sharedRunnableInstance);
        Thread thread2 = new Thread(sharedRunnableInstance);

        thread1.start();
        thread2.start();

        thread1.join(); //wait for thread 1 to terminate
        thread2.join(); //wait for thread 2 to terminate
    }

}
~~~
# 5. Thread signaling
### 1) 개념
thread signaling의 목적은 thread들이 서로 신호를 교환하도록 하는 것
### 2) 공유 객체를 이용한 signaling
thread들이 서로 신호를 보내도록 하는 간단한 방법은 공유 객체 변수에 신호 값을 설정하는 것. thread A와 thread B는 signaling을 위해 MySignal instance를 공유해야 함. 만일 이 두 thread가 서로 다른 MySignal instance를 참조하면, 이들은 서로의 신호를 감지할 수 없기 때문
~~~java
public class MySignal{
  protected boolean hasDataToProcess = false;

  public synchronized boolean hasDataToProcess(){
    return this.hasDataToProcess;
  }

  public synchronized void setHasDataToProcess(boolean hasData){
    this.hasDataToProcess = hasData;  
  }
}
~~~
### 3) busy wait
위의 예시에서 데이터를 처리하는 thread인 thread B는 데이터가 접근 가능해질 때까지 기다림. 즉, thread B는 thread A가 hasDataToProcess() method에서 true를 반환할 때까지 기다리는데 이를 busy waiting이라고 함
~~~java
protected MySignal sharedSignal = ...

...

while(!sharedSignal.hasDataToProcess()){
  //do nothing... busy waiting
}
~~~
### 4) wait(), notify() and notifyAll()
busy waiting은 CPU 활용 측면에서 효율적이지 않기 때문에 대기 중인 thread로 하여금 sleep 상태로 만드는 편이 나음. 신호를 기다리는 동안 thread의 활동을 중단하도록 하는 대기 mechanism이 있고 이를 위한 method가 wait(), notify(), notifyAll()임  
wait() method는 어느 객체에든 호출할 수 있는데 이를 호출하는 thread는 다른 thread가 notify()를 호출할 때까지 활동을 중단. wait() method 또는 notify() method를 호출하기 위해서는 thread가 반드시 해당 객체의 lock을 획득하고 있어야 함. 즉, wait() method / notify() method는 synchronized block 내에서 호출되어야 함
```# 1. Synchronization
### 1) thread interference
~~~java  
class Counter {
    private int c = 0;

    public void increment() {
        c++;
    }

    public void decrement() {
        c--;
    }

    public int value() {
        return c;
    }

}
~~~
위의 increment() method는 다음 3단계로 작동함
1. c의 현재 값 확인
2. 그 값에 +1
3. c에 결과 값 저장 
 
그런데 Thread A가 increment()를 실행하고 Thread B가 decrement()를 실행하는 경우, 다음과 같은 interleaving 발생 가능
1. Thread A: Retrieve c.
2. Thread B: Retrieve c.
3. Thread A: Increment retrieved value; result is 1.
4. Thread B: Decrement retrieved value; result is -1.
5. Thread A: Store result in c; c is now 1.
6. Thread B: Store result in c; c is now -1.  

위의 예시처럼 결과 값 c가 어떤 값을 가지게 될지 예상할 수 없고 이러한 문제를 thread interference라고 함
### 2) Memory consistency errors
#### 개념
memory consistency error는 서로 다른 thread가 같은 data에 대해 inconsistent view를 가지게 되는 것. 이를 이해하기 위해 가장 중요한 개념은 happen-before relationship
~~~java
int counter = 0;
counter++; // thread A
System.out.println(counter); // thread B
~~~
위의 예시에서 변수 counter는 thread A, B에 의해 공유됨. 만약 아래의 두 문장이 같은 thread에 의해 실행되었다면, 1이 출력되었겠지만, 서로 다른 thread에 의해 실행되는 경우, 0이 출력될지 1이 출력될지 확실하게 알 수 없음
#### 원리
multi-thread 환경에서 non-volatile 변수에 대한 작업은 성능상의 이유로 CPU cache를 사용함. 위의 예시에서 counter 변수에 volatile keyword가 없기 때문에 counter 변수가 언제 CPU cache에서 main memory로 쓰일지 알 수 없기 때문에 CPU cache의 counter 변수와 main memory의 counter 변수가 서로 다른 값을 가질 수 있는 것 
#### happens-before relationship 예시
- 어떤 명령문이 Thread.start를 호출하면, 그 명령문과 happens-before 관계를 가지고 있던 모든 명령문들이 새로운 thread에 의해 실행되는 모든 명령문들과 happens-before 관계를 가지게 됨
- 어떤 thread가 종료되고 다른 thread의 Thread.join이 return 되도록 하면, 종료된 thread에 의해 실행된 모든 명령문들이 join 이후의 모든 명령문들에 대해 happens-before 관계를 가지게 됨
### 3) synchronized methods
~~~java
public class SynchronizedCounter {
    private int c = 0;

    public synchronized void increment() {
        c++;
    }

    public synchronized void decrement() {
        c--;
    }

    public synchronized int value() {
        return c;
    }
}
~~~
count가 SynchronizedCounter의 instance라면, 위의 method들을 synchronized로 만드는 것은 다음의 2가지 효과를 가짐
1. 같은 object에 대해 synchronized method를 동시에 호출하는 것은 불가능 
2. synchronized method에서 빠져나오면, 같은 객체에 대해 synchronized method를 호출한 다음 명령문에 대해 happen-before 관계를 자동으로 만들어 줌. 즉, object의 state 변화를 다른 모든 thread가 감지 가능  

synchronized method는 thread interference나 memory consistency error를 막는 간단한 방법이지만 liveness와 관련된 문제가 있음
### 4) Atomic access
#### 개념
프로그래밍에서, atomic action이란 중간에 멈출 수 없는 action으로 nothing or all인 것을 말함. 앞선 예시에서 확인했듯이, C++라는 간단한 expression도 3가지의 단계로 분해할 수 있었기 때문에 atomic action이라고 할 수 없음 
#### 예시
- reference variable 또는 primitive variable(단, long, double 제외)에 대한 read/write
- volatile variable에 대한 read/write  
atomic action이 interleave 될 수는 없기 때문에 thread interference에 대한 걱정은 없지만, memory consistency error는 여전히 발생 가능함  
#### volatile 변수 사용
한 thread가 volatile 변수를 수정할 때, 이 변수만이 main memory로 저장되는 것이 아니라, 이 thread가 volatile 변수를 수정하기 전에 수정한 모든 변수를 함께 main memory에 저장. 그리고 thread가 volatile 변수를 main memory에서 읽어들일 때, volatile 변수를 수정하면서 main memory로 함께 저장된 다른 모든 변수들도 main memory로부터 읽어들임  
그러나 volatile 변수는 제한적으로 사용되어야 함. 두 thread가 공유되는 변수에 대해 read/write를 모두 실행할 때, main memory에 변화를 저장하기 전에 다른 thread가 접근해 값을 write할 수 있기 때문. 따라서 volatile은 공유되는 변수에 대해 한 thread만 read/write를 하고 나머지 thread들은 read만을 할 때 동기화를 보장
# 2. Liveness
concurrent application의 적시에 실행되는 능력을 liveness라고 함
### 1) Deadlock
둘 이상의 thread가 서로를 기다리면서 영원히 block된 상황
~~~java
public class TreeNode {
 
  TreeNode parent   = null;  
  List     children = new ArrayList();

  public synchronized void addChild(TreeNode child){
    if(!this.children.contains(child)) {
      this.children.add(child);
      child.setParentOnly(this);
    }
  }
  
  public synchronized void addChildOnly(TreeNode child){
    if(!this.children.contains(child){
      this.children.add(child);
    }
  }
  
  public synchronized void setParent(TreeNode parent){
    this.parent = parent;
    parent.addChildOnly(this);
  }

  public synchronized void setParentOnly(TreeNode parent){
    this.parent = parent;
  }
}
~~~
위의 예시에서 thread A가 parent.addChild(child) method를, Thread B는 child.setParent(parent) method를 각각 동시에 같은 parent와 child instance에 호출한다면, deadlock 발생 가능. 다음은 deadlock 발생 과정
1. 먼저 Thread A가 parent.addChild(child)를 호출하면, addChild()는 동기화된 method이기 때문에 Thread A는 parent 객체에 lock을 검
2. Thread B가 child.setParent(parent)를 호출하면, setParent()도 동기화된 method이기 때문에 Thread B는 child 객체에 lock을 검
3. Thread A가 child.setParentOnly() method를 호출하는데 child 객체가 Thread B에 의해 lock이 걸려서 Thread A는 blocked 상태가 됨
4. 마찬가지로 Thread B도 blocked 상태가 됨  

### 2) Deadlock 방지
#### lock 정렬
모든 lock이 항상 같은 순서로 획득된다는 보장이 있으면 deadlock이 발생할 수 없다는 점에서 착안한 개념
~~~
Thread 1:

  lock A 
  lock B

Thread 2:

   wait for A
   lock C (when A locked)

Thread 3:

   wait for A
   wait for B
   wait for C
~~~
위의 예시에서 thread 2, thread 3은 먼저 A의 lock을 획득해야 C의 lock을 획들할 수 있음. thread 1이 A의 lock을 가지고 있기 때문에 thread 2, thread 3은 일단 A의 lock이 풀릴 때까지 기다려야 하고, B나 C의 lock을 시도하기 전에 반드시 A의 lock을 계속 시도하게 됨
#### lock timeout
thread가 lock을 획득하기 위해 기다리는 시간을 미리 정해놓고, 그 시간 내에 lock을 획득하지 못하면, 자신이 가진 모든 lock을 해제하고 일정 시간 기다린 후 다시 lock 시도
~~~ 
Thread 1 locks A
Thread 2 locks B

Thread 1 attempts to lock B but is blocked
Thread 2 attempts to lock A but is blocked

Thread 1's lock attempt on B times out
Thread 1 backs up and releases A as well
Thread 1 waits randomly (e.g. 257 millis) before retrying.

Thread 2's lock attempt on A times out
Thread 2 backs up and releases B as well
Thread 2 waits randomly (e.g. 43 millis) before retrying
~~~
위의 예시에서 Thread 2는 Thread 1보다 약 200millis 정도 먼저 lock 획득. Thread 1은 Thread 2의 작업이 끝나면 lock 획득. lock timeout은 꼭 deadlock에 대해서만 적용되는 것은 아니고 단순히 작업을 처리하기 위해 lock을 오래 잡고 있으면 적용 가능
#### deadlock 감지
lock data structure 활용하는 방식으로 다음은 작동 과정
1. 어떤 thread가 lock을 요청했는데 이 요청이 거부되면, deadlock을 확인하기 위해 lock graph를 가로지르며 체크
2. deadlock이 감지되면, 모든 lock을 해체 및 백업하고 무작위 시간을 대기한 뒤 재시도
3. 이때, 여러 thread가 동시에 같은 lock을 요청하면 다시 deadlock이 발생하니까 우선순위에 따라 일부 thread만 백업을 하도록 하기도 함
### 3) Starvation and livelock
#### starvation
어떤 thread가 공유 자원에 대해 정상적인 접근을 할 수 없는 상황으로, 이는 공유자원이 'greedy' thread에 의해 오랜 기간 사용 불가능할 때 발생
#### livelock
thread A는 다른 thread B의 action에 대한 응답으로서 동작. 그런데 만약 thread B는 thread A의 action에 대한 응답으로 동작한다면, deadlock처럼 진전이 불가능. 그렇지만 deadlock과는 달리, thread가 block 된 것은 아님

# 3. java memory model
### 1) 내부 구조
- 기본형 지역변수는 thread stack에 저장
- 객체를 참조하는 지역변수의 경우 변수는 thread stack에 저장되지만 객체는 heap 영역에 저장 
- 객체는 method를 가질 수 있고 그 method가 지역변수를 가질 수 있는데, 그 지역변수 또한 thread stack에 저장
- 객체의 멤버 변수는 객체와 함께 heap에 저장
- static 변수 또한 class의 정의와 함께 heap에 저장  
![java memory model](https://user-images.githubusercontent.com/41356074/72215795-7cc80200-355b-11ea-975f-87fe5c48c129.png)
### 2) 예시
- 두 thread의 지역변수 local variable2는 heap에 위치한 객체 Object3를 가리킴. 이 두 thread는 하나의 객체를 가리키는 서로 다른 지역변수를 가짐
- 두 thread에 의해 공유된 객체 Object3은 다른 객체 Object2, Object4로의 참조를 가지고 있음. 객체가 heap 영역에서 다른 객체를 참조하고 있으니 이 참조를 지닌 변수는 당연히 멤버 변수
- 각 thread의 methodTwo()의 local variable1은 각각 Object1, Object5를 참조하고 있음  
![java memory model](https://user-images.githubusercontent.com/41356074/72215886-c36a2c00-355c-11ea-8783-f083b4b4a705.png)
- 아래 예시에서 2개의 thread가 run()을 실행하면 위의 diagram 구현
- methodOne()의 localVariable1은 각 thread stack에 개별적으로 위치. 한 thread에서 이 변수를 변경해도 다른 thread는 모름
- methodOne()의 localVariable2 또한 각 thread stack에 개별적으로 위치하지만 heap에 위치한 같은 객체를 참조. localVariable2는 MysharedObject의 static 변수를 통해 instance 참조. 그런데 static 변수는 JVM의 heap 영역에 하나만 존재 가능하기 때문에 두 thread가 각각 가진 localVariable2는 같은 instance를 참조하게 되는 것
- methodTwo()의 지역변수 localVariable1은 Integer 타입의 참조 변수이고, methodTwo()는 이 변수에 Integer instance를 세팅함. localVariable1의 참조는 thread가 methodTwo()를 호출할 때마다 새로 생성되기 때문에 앞의 Object2, Object4는 각각 heap에 저장되지만, methodTwo()의 localVariable1은 methodTwo()가 실행될 때마다 서로 개별적인 Integer instance가 생성되는 것
~~~java
public class MyRunnable implements Runnable() {

    public void run() {
        methodOne();
    }

    public void methodOne() {
        int localVariable1 = 45;

        MySharedObject localVariable2 = MySharedObject.sharedInstance;

        //... do more with local variables.

        methodTwo();
    }

    public void methodTwo() {
        Integer localVariable1 = new Integer(99);

        //... do more with local variable.
    }
}
public class MySharedObject {

    //static variable pointing to instance of MySharedObject

    public static final MySharedObject sharedInstance = new MySharedObject();


    //member variables pointing to two objects on the heap

    public Integer object2 = new Integer(22);
    public Integer object4 = new Integer(44);

    public long member1 = 12345;
    public long member1 = 67890;
}
~~~
# 4. ThreadLocal
### 1) 개념
java ThreadLocal class는 단 하나의 thread에 의해 읽고 쓰일 수 있는 변수를 생성할 수 있도록 함. 때문에 만일 두 thread가 같은 코드를 실행하고 이 코드가 하나의 ThreadLocal 변수를 참조하더라도 두 thread는 서로의 ThreadLocal 변수에 접근할 수 없음
### 2) 사용법
각 thread는 한 번씩만 ThreadLocal 객체를 생성할 수 있음
#### 생성
~~~java
private ThreadLocal myThreadLocal = new ThreadLocal();
~~~
#### 값 저장
~~~java
myThreadLocal.set("A thread local value");
~~~
#### 값 반환
~~~java
String threadLocalValue = (String) myThreadLocal.get();
~~~
#### 초기화
ThreadLocal의 initialValue()를 overriding함으로써 ThreadLocal 초기 값 설정 가능. 아래 코드를 사용하는 모든 thread들은 set()으로 값을 설정하지 않아도 get()을 호출하면 다음의 초기 값 확인 가능
~~~java
private ThreadLocal myThreadLocal = new ThreadLocal<String>() {
    @Override protected String initialValue() {
        return "This is the initial value";
    }
};  
~~~
### 3) 예시
Runnable instance인 MyRunnable class의 instance를 하나 생성하여 2개의 thread에게 전달. 각 thread는 run() method를 호출하고 ThreadLocal instance에 서로 다른 값을 설정함. 만약 여기서 ThreadLocal 객체가 아니고 set() method가 동기화되어 있다면, 두 번째 thread 값이 첫 번째 thread 값을 덮어썼을 것. 그러나 여기서는 ThreadLocal이기 때문에 서로 다른 값을 가짐
~~~java
public class ThreadLocalExample {


    public static class MyRunnable implements Runnable {

        private ThreadLocal<Integer> threadLocal =
               new ThreadLocal<Integer>();

        @Override
        public void run() {
            threadLocal.set( (int) (Math.random() * 100D) );
    
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
            }
    
            System.out.println(threadLocal.get());
        }
    }


    public static void main(String[] args) {
        MyRunnable sharedRunnableInstance = new MyRunnable();

        Thread thread1 = new Thread(sharedRunnableInstance);
        Thread thread2 = new Thread(sharedRunnableInstance);

        thread1.start();
        thread2.start();

        thread1.join(); //wait for thread 1 to terminate
        thread2.join(); //wait for thread 2 to terminate
    }

}
~~~
# 5. Thread signaling
### 1) 개념
thread signaling의 목적은 thread들이 서로 신호를 교환하도록 하는 것
### 2) 공유 객체를 이용한 signaling
thread들이 서로 신호를 보내도록 하는 간단한 방법은 공유 객체 변수에 신호 값을 설정하는 것. thread A와 thread B는 signaling을 위해 MySignal instance를 공유해야 함. 만일 이 두 thread가 서로 다른 MySignal instance를 참조하면, 이들은 서로의 신호를 감지할 수 없기 때문
~~~java
public class MySignal{
  protected boolean hasDataToProcess = false;

  public synchronized boolean hasDataToProcess(){
    return this.hasDataToProcess;
  }

  public synchronized void setHasDataToProcess(boolean hasData){
    this.hasDataToProcess = hasData;  
  }
}
~~~
### 3) busy wait
위의 예시에서 데이터를 처리하는 thread인 thread B는 데이터가 접근 가능해질 때까지 기다림. 즉, thread B는 thread A가 hasDataToProcess() method에서 true를 반환할 때까지 기다리는데 이를 busy waiting이라고 함
~~~java
protected MySignal sharedSignal = ...

...

while(!sharedSignal.hasDataToProcess()){
  //do nothing... busy waiting
}
~~~
### 4) wait(), notify() and notifyAll()
busy waiting은 CPU 활용 측면에서 효율적이지 않기 때문에 대기 중인 thread로 하여금 sleep 상태로 만드는 편이 나음. 신호를 기다리는 동안 thread의 활동을 중단하도록 하는 대기 mechanism이 있고 이를 위한 method가 wait(), notify(), notifyAll()임  
wait() method는 어느 객체에든 호출할 수 있는데 이를 호출하는 thread는 다른 thread가 notify()를 호출할 때까지 활동을 중단. wait() method 또는 notify() method를 호출하기 위해서는 thread가 반드시 해당 객체의 lock을 획득하고 있어야 함. 즉, wait() method / notify() method는 synchronized block 내에서 호출되어야 함  
~~~java
public class MonitorObject{
}

public class MyWaitNotify{

  MonitorObject myMonitorObject = new MonitorObject();

  public void doWait(){
    synchronized(myMonitorObject){
      try{
        myMonitorObject.wait();
      } catch(InterruptedException e){...}
    }
  }

  public void doNotify(){
    synchronized(myMonitorObject){
      myMonitorObject.notify();
    }
  }
}
~~~
