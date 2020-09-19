# 1. Multithreading
### 1) 개념
다수의 thread를 동시에 실행하는 것을 multithreading이라고 함
### 2) unit of concurrency
- multiprocessing : 여러 processor/CPU가 동시에 실행되는 것으로 동시성 단위는 CPU
- multitasking : 하나의 CPU에서 여러 task/process가 동시에 실행되는 것으로 동시성 단위는 process
- multithreading : 같은 프로그램 내의 여러 thread가 동시에 실행되는 것으로 동시성 단위는 thread
### 3) 장점
#### 향상된 자원 활용성
multithreading 이전. 읽기 작업에서는 디스크가 데이터를 읽는 것을 기다리는 데에 CPU시간 대부분을 소모하므로 작업의 순서를 바꿔 CPU 효율성을 높일 수 있음
~~~
  5 seconds reading file A
  2 seconds processing file A
  5 seconds reading file B
  2 seconds processing file B
-----------------------
 14 seconds total
~~~
multithreading 이후. fileB를 읽는 동안 CPU 프로세스가 fileA를 처리함으로써 효율성 개선
~~~
  5 seconds reading file A
  5 seconds reading file B + 2 seconds processing file A
  2 seconds processing file B
-----------------------
 12 seconds total
~~~
#### 프로그램 반응성 향상
여러 port로 사용자의 요청을 받는 server 어플리케이션에서, single thread를 이용하면 다음과 같음. 어떤 요청을 처리하는 데 시간이 오래 걸리면, 그동안은 새로운 client의 요청을 받을 수 없기 때문에 반응성이 안 좋음
~~~
 while(server is active){
    listen for request
    process request
  }
~~~
listening thread와 worker thread를 따로 두면, listening thread가 요청 받은 것을 바로 worker thread에게 맡기고 요청 대기 상태로 돌아감으로써 반응성 향상 가능
~~~
while(server is active){
    listen for request
    hand request to worker thread
  }
~~~
### 4) 단점
#### context switching 비용
한 thread에서 다른 thread로 전환할 때, CPU는 현재 thread의 로컬 데이터, 프로그램 포인터 등을 저장하고 다음 실행될 thread의 로컬 데이터, 프로그램 포인터 등을 불러와야 함
#### 자원 소비 증가
thread는 CPU시간 뿐만 아니라 local stack을 유지하기 위한 메모리도 필요함. 아래의 코드에서 thread를 100개 만들었을 때와 10개 만들었을 때의 memory 사용량을 대략적으로 비교했을 때, 그 차이가 큰 것으로 확인함
~~~java
public class thread extends Thread {
    public void run()
    {
        System.out.println("Used Memory : " + (Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory()));
    }
}

class ExtendingExample
{
    public static void main(String args[])
    {
        long preUseMemory = (Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory());

        thread[] threads = new thread[100];

        for(int i = 0; i < 10; i++)
            threads[i] = new thread();

        for(int i = 0; i < 10; i++) {
            threads[i].start();
        }
    }
}
~~~
#### thread 10개 만든 경우
~~~
Used Memory : 4489976
Used Memory : 5077224
Used Memory : 4196352
Used Memory : 3441400
Used Memory : 3735024
Used Memory : 4783600
Used Memory : 3147776
Used Memory : 4028648
~~~
#### thread 100개 만든 경우
~~~
Used Memory : 24332160
Used Memory : 5459840
Used Memory : 11075056
Used Memory : 7929328
Used Memory : 19089280
Used Memory : 24334208
Used Memory : 19093376
Used Memory : 13324160
Used Memory : 20139904
~~~


# 2. Thread in java
### 1) 생성
#### Thread creation by extending Thread class
~~~java
class Count extends Thread
{
   Count()
   {
     super("my extending thread");
     System.out.println("my thread created" + this);
     start();
   }
   public void run()
   {
     try
     {
        for (int i=0 ;i<10;i++)
        {
           System.out.println("Printing the count " + i);
           Thread.sleep(1000);
        }
     }
     catch(InterruptedException e)
     {
        System.out.println("my thread interrupted");
     }
     System.out.println("My thread run is over" );
   }
}
class ExtendingExample
{
   public static void main(String args[])
   {
      Count cnt = new Count();
      try
      {
         while(cnt.isAlive())
         {
           System.out.println("Main thread will be alive till the child thread is live");
           Thread.sleep(1500);
         }
      }
      catch(InterruptedException e)
      {
        System.out.println("Main thread interrupted");
      }
      System.out.println("Main thread's run is over" );
   }
}
~~~
#### Thread creation by implementing Runnable Interface
~~~java
class Count implements Runnable
{
   Thread mythread ;
   Count()
   { 
      mythread = new Thread(this, "my runnable thread");
      System.out.println("my thread created" + mythread);
      mythread.start();
   }
   public void run()
   {
      try
      {
        for (int i=0 ;i<10;i++)
        {
          System.out.println("Printing the count " + i);
          Thread.sleep(1000);
        }
     }
     catch(InterruptedException e)
     {
        System.out.println("my thread interrupted");
     }
     System.out.println("mythread run is over" );
   }
}
class RunnableExample
{
    public static void main(String args[])
    {
       Count cnt = new Count();
       try
       {
          while(cnt.mythread.isAlive())
          {
            System.out.println("Main thread will be alive till the child thread is live"); 
            Thread.sleep(1500);
          }
       }
       catch(InterruptedException e)
       {
          System.out.println("Main thread interrupted");
       }
       System.out.println("Main thread run is over" );
    }
}
~~~
### 2) 두 가지 생성 방법 비교
#### 상속 가능성
Runnable interface를 이용해서 thread를 생성하면, 다른 class를 상속 받을 수 있음
#### extending class vs implementing interface
- thread를 상속하면 각 thread들이 개별적인 객체를 갖게 되는 반면,  
- runnable를 implement하면 각 thread들이 같은 객체의 instance를 공유하게 됨
- 아래의 예시를 보면, runnable interface에 의해서는 하나의 instance만 만들어지기 때문에 서로 다른 thread들에 의해 공유됨. 그래서 Output에서 counter 값이 증가되는 것
- 반면, Thread class를 상속하면, 모든 thread들에 대해 별개의 instance를 만들어야 하기 때문에 각 instance에 대해 memory를 따로 할당하고 각각이 서로 다른 counter 값을 갖게 됨
#### 언제 runnable을 사용해야 할까?
- 여러 thread가 공유 자원에 접근할 수 있도록 하려면 runnable interface를 사용하는 것이 좋음. 여기에 Thread class 상속하는 방식을 쓰면, 여러 객체를 만들게 되기 때문에 memory 낭비 발생
- Thread class의 run() method만 override할 생각인 경우에는 runnable interface 사용. 기본적으로 부모 class에서 override할 method가 없는데 상속하는 것은 의미가 없기 때문
~~~java
//Implement Runnable Interface...
 class ImplementsRunnable implements Runnable {

private int counter = 0;

public void run() {
    counter++;
    System.out.println("ImplementsRunnable : Counter : " + counter);
 }
}

//Extend Thread class...
class ExtendsThread extends Thread {

private int counter = 0;

public void run() {
    counter++;
    System.out.println("ExtendsThread : Counter : " + counter);
 }
}

//Use the above classes here in main to understand the differences more clearly...
public class ThreadVsRunnable {

public static void main(String args[]) throws Exception {
    // Multiple threads share the same object.
    ImplementsRunnable rc = new ImplementsRunnable();
    Thread t1 = new Thread(rc);
    t1.start();
    Thread.sleep(1000); // Waiting for 1 second before starting next thread
    Thread t2 = new Thread(rc);
    t2.start();
    Thread.sleep(1000); // Waiting for 1 second before starting next thread
    Thread t3 = new Thread(rc);
    t3.start();

    // Creating new instance for every thread access.
    ExtendsThread tc1 = new ExtendsThread();
    tc1.start();
    Thread.sleep(1000); // Waiting for 1 second before starting next thread
    ExtendsThread tc2 = new ExtendsThread();
    tc2.start();
    Thread.sleep(1000); // Waiting for 1 second before starting next thread
    ExtendsThread tc3 = new ExtendsThread();
    tc3.start();
 }
}
~~~
##### Output
~~~
ImplementsRunnable : Counter : 1
ImplementsRunnable : Counter : 2
ImplementsRunnable : Counter : 3
ExtendsThread : Counter : 1
ExtendsThread : Counter : 1
ExtendsThread : Counter : 1
~~~
### 3) thread's several states
thread는 특정 순간에 하나의 state만 가능
- NEW : A thread that has not yet started
- RUNNABLE : A thread executing in the Java virtual machine
- BLOCKED : A thread that is blocked waiting for a monitor lock
- WAITING : A thread that is waiting indefinitely for another thread to perform a particular action
- TIMED_WAITING : A thread that is waiting for another thread to perform an action for up to a specified waiting time
- TERMINATED : A thread that has exited is in this state  

![thread lifecycle](https://media.oss.navercorp.com/user/16758/files/42c04280-36b8-11ea-835d-f2eb9b70fb4c)
### 4) methods of Thread class
- getName() : thread의 이름 반환
- getPriority() : thread의 우선순위 반환
- isAlive() : thread가 아직 running 상태인지 확인
- join() : thread가 terminated 상태가 될 때까지 대기. parent thread에 의해 호출되면, child thread가 종료될 때까지 대기 
- run() : thread 진입점
- sleep() : 일정 시간 thread 중지
- start() : thread의 run() method를 호출함으로써 thread 시작시킴
### 5) start() method
thread를 생성할 때, thread class를 상속하든 runnable interface를 이용하든 run() 함수를 override 함. 그런데 thread를 시작시킬 때, 그 run() 함수를 곧바로 호출하지 않고 start() 함수를 호출하는 이유는 무엇인가?
#### What happens when a function is called?
1. argument evaluation
2. call stack에 새로운 stack frame push
3. parameter 초기화
4. method body 실행
5. 결과값 반환 후 현재 stack frame은 call stack에서 pop  

따라서 start() 함수의 목적은 해당 thread를 위해 별도의 call stack을 만드는 것. 만약 run()으로 thread를 시작하면, 모든 thread가 같은 call stack에 들어가서 모든 thread가 같은 id값을 갖게 되고 따라서 thread끼리 구분을 할 수 없게 됨
### 6) Main thread
java program이 시작되면, 한 thread가 바로 실행되는데 이를 main thread라고 함
- main thread를 호출하기 위해서는 currentThread() method 사용
- main thread의 기본 우선순위는 5이고, main thread로부터 상속 받은 thread들도 같은 우선순위 값을 가짐

# 3. thread 안전성 & 공유 자원
다수의 thread에 의한 동시 호출에서 안정성이 보장되는 코드를 thread-safe라고 함
### 1) 지역변수
지역변수는 각 thread의 stack에 저장되기 때문에 지역변수는 thread 간에 공유되지 않음. 즉, 모든 기본형 지역변수는 thread-safe
### 2) 지역 객체 참조
모든 객체는 공유 메모리인 heap에 저장되기 때문에 객체 참조는 각 thread의 stack에 저장되는 것이 아님. 지역적으로 생성된 객체가 자신이 생성된 method에서 벗어나지 않으면, 이 객체는 thread-safe. 이 객체는 다른 method로 넘겨질 수 있지만 그 어떤 method나 객체도 이 넘겨진 객체를 다른 thread로 하여금 접근하도록 할 순 없음  
아래 예시에서 someMethod()를 실행하는 각 thread는 자신만의 LocalObject instance를 가지며, localObject에 그 instance의 참조를 할당하기 때문에 LocalObject는 thread-safe
~~~java
public void someMethod(){

  LocalObject localObject = new LocalObject();

  localObject.callMethod();
  method2(localObject);
}

public void method2(LocalObject localObject){
  localObject.setValue("value");
}
~~~
### 3) 객체 멤버 변수
객체 멤버변수는 그 객체를 따라 heap에 저장됨. 때문에 만약 두 thread가 객체 instance의 method를 호출하고 그 method가 객체 멤버변수를 update하면 이 method는 thread-safe 하지 않음  
아래의 예시에서 NotThreadSafe의 instance인 sharedInstance를 만들어 두 thread가 공유하고 있음. 따라서 두 thread가 동시에 add()를 호출하면, 경합 조건을 일으킴
~~~java
public class NotThreadSafe{
    StringBuilder builder = new StringBuilder();

    public add(String text){
        this.builder.append(text);
    }
}
~~~
~~~java
NotThreadSafe sharedInstance = new NotThreadSafe();

new Thread(new MyRunnable(sharedInstance)).start();
new Thread(new MyRunnable(sharedInstance)).start();

public class MyRunnable implements Runnable{
  NotThreadSafe instance = null;

  public MyRunnable(NotThreadSafe instance){
    this.instance = instance;
  }

  public void run(){
    this.instance.add("some text");
  }
}
~~~
#### 경합조건이 발생하지 않는 예시
서로 다른 instance를 이용하는 방식으로 수정
~~~java
new Thread(new MyRunnable(new NotThreadSafe())).start();
new Thread(new MyRunnable(new NotThreadSafe())).start();
~~~

# 4. java memory model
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

# 5. Synchronization
multithreading은 program에 있어서 비동기화된 작업이므로 다음과 같은 두 가지 문제를 발생시킬 수 있음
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

# 6. Synchronized keyword
### 1) 개념
- 공유 자원에 대해 여러 개의 thread가 접근해야 할 때, 그 자원을 한 번에 하나의 thread만 접근할 수 있도록 해야 하는데 이를 synchronization이라 함
- java에서는 synchronous method 이용. 어떤 thread가 synchronized method 내에 있으면, 다른 어떤 thread도 같은 객체에 대해 다른 synchronized method를 호출할 수 없음
### 2) synchronized 함수 사용
함수에 synchronized를 걸면, 그 함수가 포함된 해당 객체에 lock를 거는 것과 같음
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
synchronized 함수를 사용하는 것은 다음 두 가지 문제점이 있음
1. synchronized 함수 전체에 lock이 걸림
2. synchronized 함수를 포함한 객체에 lock이 걸림
### 3) synchronized block 사용
1. synchronized 함수에 lock이 걸리는 문제 해결 - 아래의 예시에서 mlist에 동시에 접근하는 것만 lock하면 되기 때문에 필요한 부분만 synchronized로 묶음
~~~java
public class SyncBlock1 { 
	public ArrayList<Integer> mList = new ArrayList<>(); 
	
	public static void main(String[] agrs) throws InterruptedException { 
		SyncBlock1 syncblock1 = new SyncBlock1(); 
		System.out.println("Test start!"); 
		Thread t1 = new Thread(() -> { 
			for (int i = 0; i<10000; i++) {syncblock1.add(i);}
		 }); 

		Thread t2 = new Thread(() -> { 
			for (int i = 0; i<10000; i++) {syncblock1.add(i);}
		 }); 
		
		t1.start(); 
		t2.start(); 

		t1.join(); 
		t2.join(); 
		
		System.out.println(syncblock1.mList.size()); 
		System.out.println("Test end!"); 
	} 
	public void add(int val) { 
		/* 
		* Code for synchronization is not needed 
		* 
		*/ 
		synchronized(this) { 
			if (mList.contains(val) == false) { 
				mList.add(val); 
			} 
		} 
	}
 }
~~~
synchronized block의 인자 값은 lock을 거는 대상인데 위의 예시와 같이 this로 표기하면 해당 객체 내에 있는 모든 synchronized block에 lock이 걸림. 즉, 여러 thread가 들어와서 각기 다른 synchronized 부분을 호출해도 this라는 자기 자신에 대한 lock을 사용하기 때문에 대기해야 함
~~~java
public class SyncBlock2 { 
	private HashMap<String, String> mMap1 = new HashMap<>(); 
	private HashMap<String, String> mMap2 = new HashMap<>(); 

	public static void main(String[] agrs) { 
		SyncBlock2 syncblock2 = new SyncBlock2(); 
		System.out.println("Test start!"); 
		new Thread(() -> { 
			for (int i = 0; i<10000; i++) { 
				syncblock2.put1("A","B"); 
				syncblock2.get2("C"); }
 		}).start(); 
		
		new Thread(() -> { 
			for (int i = 0; i<10000; i++) { 
				syncblock2.put2("C","D"); 
				syncblock2.get1("A"); 
				} 
		}).start(); 
		System.out.println("Test end!"); 
	} 
	public void put1(String key, String value) { 
		synchronized(this) { 
			mMap1.put(key, value);
 		} 
	} 
	public String get1(String key) { 
		synchronized(this) { 
			return mMap1.get(key); 
		} 
	} 
	public void put2(String key, String value) { 
		synchronized(this) { 
			mMap2.put(key, value); 
		} 
	} 
	public String get2(String key) { 
		synchronized(this) { 
			return mMap2.get(key); 
		} 
	} 
}
~~~
위의 예시에서 synchronized(this) block으로 감싼 부분은 동시에 호출되지 않음. 왜냐하면 lock의 대상이 this이기 때문에 synchronized(this) block으로 감싼 나머지 block들은 해당 lock이 풀릴 때까지 대기.  
하지만 위의 예시에서 lock이 필요한 것은 같은 hashmap에 동시에 접근하는 경우이기 때문에 put1(), get1()을 하나의 block으로, put2()와 get2()를 하나의 block으로 만드는 것이 좋음
2. synchronized 함수를 포함한 객체 내에 있는 모든 synchronized block에 lock이 걸리는 문제 해결  
synchronized block의 인자를 this가 아닌 object1, object2로 나눔으로써 필요한 부분만 동기화될 수 있도록 함
~~~java
public class SyncBlock2 { 
	private HashMap<String, String> mMap1 = new HashMap<>(); 
	private HashMap<String, String> mMap2 = new HashMap<>(); 

	private final Object object1 = new Object(); 
	private final Object object2 = new Object(); 
	
	public static void main(String[] agrs) { 
		SyncBlock2 syncblock2 = new SyncBlock2(); 
		System.out.println("Test start!"); 
		new Thread(() -> { 
			for (int i = 0; i<10000; i++) { 
				syncblock2.put1("A","B"); 
				syncblock2.get2("C"); 
				} 
		}).start(); 

		new Thread(() -> { 
			for (int i = 0; i<10000; i++) { 
				syncblock2.put2("C","D"); 
				syncblock2.get1("A"); 
			} 
		}).start(); 
		System.out.println("Test end!"); 

	} 
	
	public void put1(String key, String value) { 
		synchronized(object1) { 
			mMap1.put(key, value); 
		} 
	} 
	public String get1(String key) { 
		synchronized(object1) { 
			return mMap1.get(key); 
		} 
	} 
	public void put2(String key, String value) { 
		synchronized(object2) { 
			mMap2.put(key, value); 
		} 
	} 
	public String get2(String key) { 
		synchronized(object2) { 
			return mMap2.get(key); 
		} 
	} 
}
~~~
### 4) static 함수의 synchronization
앞에서는 객체를 대상으로 lock을 거는 방법들 소개. 객체 없이 호출하는 static 함수는 synchronized keyword 사용 시 어떻게 되는가?
~~~java
public class StaticFunction { 
	private static String HERO; 
	
	public static void main(String[] agrs) { 
		System.out.println("Test start!"); 
		new Thread(() -> { 
			for (int i = 0; i < 1000000; i++) { 
				StaticFunction.batman(); 
			} 
		}).start(); 

		new Thread(() -> { 
			for (int i = 0; i < 1000000; i++) { 
				StaticFunction.superman(); 
			} 
		}).start(); 
	} 

	public static synchronized void batman() { 
		HERO = "batman"; 

		try { 
			long sleep = (long) (Math.random() * 100); 
			Thread.sleep(sleep); 
			if ("batman".equals(HERO) == false) { 
				System.out.println("synchronization broken - batman"); 
			} 
		} catch (InterruptedException e) { 
			e.printStackTrace(); 
		} 
	} 
	
	public static synchronized void superman() { 
		HERO = "superman"; 
		try { 
			long sleep = (long) (Math.random() * 100); 
			Thread.sleep(sleep); 	
			if ("superman".equals(HERO) == false) { 
				System.out.println("synchronization broken - superman"); 
			} 
		} catch (InterruptedException e) { 
			e.printStackTrace(); 
		} 
	} 
}
~~~
batman(), superman() 함수는 HERO란 static 변수에 각각 다른 값을 넣고 random 시간 sleep 후에 값을 체크. 값이 변했으면 "synchronization broken"이란 메시지 출력  
결과적으로 "synchronization broken"이라는 메시지는 출력되지 않음. static 함수에 synchronized keyword를 사용하는 경우, 해당 class를 lock
### 5) static synchronized 함수와 synchronized 함수의 혼용
위의 예시에 ironman()이라는 static이 아닌 함수 추가한다면? 객체를 생성해서 호출해야 함
~~~java
public class StaticFunction { 
	private static String HERO; 

	public static void main(String[] agrs) { 
		System.out.println("Test start!"); 
		new Thread(() -> { 
			for (int i = 0; i < 1000000; i++) { 
				StaticFunction.batman(); 
			} 
		}).start(); 
		new Thread(() -> { 
			for (int i = 0; i < 1000000; i++) { 
				StaticFunction.superman(); 
			} 
		}).start(); 
	
		StaticFunction sfunction = new StaticFunction(); 
		new Thread(() -> { 
			for (int i = 0; i < 1000000; i++) { 
				sfunction.ironman(); 
			} 
		}).start(); 
		System.out.println("Test end!"); 
	} 
	
	public static synchronized void batman() { 
		HERO = "batman"; 
		try { 
			long sleep = (long) (Math.random() * 100); 
			Thread.sleep(sleep); 
			if ("batman".equals(HERO) == false) { 
				System.out.println("synchronization broken - batman"); 	
			} 
		} catch (InterruptedException e) { 
			e.printStackTrace(); 
		} 
	} 
	
	public static synchronized void superman() { 
		HERO = "superman"; 
		try { 
			long sleep = (long) (Math.random() * 100); 
			Thread.sleep(sleep); 
			if ("superman".equals(HERO) == false) { 
				System.out.println("synchronization broken - superman"); 
			} 
		} catch (InterruptedException e) { 
			e.printStackTrace(); 
		} 
	} 
	
	public synchronized void ironman() { 
		HERO = "ironman"; 
		try { 
			long sleep = (long) (Math.random() * 100); 
			Thread.sleep(sleep); 
			if ("ironman".equals(HERO) == false) { 
				System.out.println("synchronization broken - ironman"); 
			} 
		} catch (InterruptedException e) { 
			e.printStackTrace(); 
		} 
	} 
}
~~~
위의 예시에서는 3개의 thread가 각각 백만 번씩 돌면서 3개의 함수 호출하는데, "synchronization broken"이라는 메시지가 출력됨. batman()과 superman()은 class를 대상으로 lock을 하지만, ironman()은 생성된 객체를 기준으로 lock을 하기 때문에 ironman()이 HERO변수를 계속 바꿈  
결과적으로, multi-thread 환경에서는 new로 객체를 생성해서 쓰는 것이 좋음

# 7. ThreadLocal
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
### 4) 적용 예시
thread-safe하지 않은 객체를 만들었는데 동기화된 접근을 피하고 싶은 경우에 사용. 아래의 예시처럼 각 thread가 각각의 instance를 가지도록 할 때 사용
~~~java
public class Foo
{
    // SimpleDateFormat is not thread-safe, so give one to each thread
    private static final ThreadLocal<SimpleDateFormat> formatter = new ThreadLocal<SimpleDateFormat>(){
        @Override
        protected SimpleDateFormat initialValue()
        {
            return new SimpleDateFormat("yyyyMMdd HHmm");
        }
    };

    public String formatIt(Date date)
    {
        return formatter.get().format(date);
    }
}
~~~
# 8. Thread signaling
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
waiting thread는 doWait() 호출, notifying thread는 doNotify() 호출. 위의 예시에서 확인할 수 있듯이, wait(), notify(), notifyAll() method는 이들을 호출하는 객체에 대한 lock을 가지고 있지 않으면 호출할 수 없기 때문에 모두 synchronized block 내에 위치  
그런데 waiting thread가 wait()를 실행하면, 해당 객체에 lock이 걸리기 때문에 notifying thread가 notify()를 호출할 수 없지 않을까? 그렇지 않음. thread가 wait()을 호출하면, 해당 객체에 대한 lock을 풀기 때문에 다른 thread가 해당 객체에 대해 wait() / notify() / notifyAll()을 호출할 수 있는 것  
notify()에 의해 깨어난 thread는 wait()에 의한 상태를 벗어나기 위해 lock을 다시 획득해야 함

# 9. Liveness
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
위의 예시에서 thread 2, thread 3은 먼저 A의 lock을 획득해야 C의 lock을 획득할 수 있음. thread 1이 A의 lock을 가지고 있기 때문에 thread 2, thread 3은 일단 A의 lock이 풀릴 때까지 기다려야 하고, B나 C의 lock을 시도하기 전에 반드시 A의 lock을 계속 시도하게 됨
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







# 10. Locks
### 1) 개념
synchronized block과 유사한 thread synchronization 매커니즘
### 2) 예시
#### synchronized block 이용
synchronized block을 보면, return ++count;은 한 시점에 한 thread에 의해서만 수행될 수 있음을 보장
~~~java
public class Counter{

  private int count = 0;

  public int inc(){
    synchronized(this){
      return ++count;
    }
  }
}
~~~
#### synchronized block 대신 lock 이용
lock()은 Lock instance에 lock을 걸어, unlock()이 호출될 때까지 lock()을 호출하는 모든 thread가 blocked 되도록 함 
~~~java
public class Counter{

  private Lock lock = new Lock();
  private int count = 0;

  public int inc(){
    lock.lock();
    int newCount = ++count;
    lock.unlock();
    return newCount;
  }
}
~~~
#### Lock 구현
isLocked이 true인 동안, lock()을 호출하는 thread는 wait() 호출을 통해 대기 상태가 됨. 어떤 thread가 notify()의 호출이 없는데도 깨어난 경우, isLocked의 값을 통해 대기 상태가 될지, 다음 동작을 수행할지를 결정해 줌. isLocked가 false이면, isLocked를 true로 설정하여 Lock instance에 lock이 걸렸음을 표시  
critical section(위의 예시에서 lock()과 unlock() 사이)의 코드 실행을 완료한 thread는 unlock()을 호출해 isLocked를 false로 설정하고 대기 중인 thread를 깨움
~~~java
public class Lock{

  private boolean isLocked = false;

  public synchronized void lock() throws InterruptedException{
    while(isLocked){
      wait();
    }
    isLocked = true;
  }

  public synchronized void unlock(){
    isLocked = false;
    notify();
  }
}
~~~
### 3) lock 재진입
#### synchronized block
synchronized block은 재진입이 허용됨. 한 thread가 synchronized block에 진입하여 객체의 lock을 획득하면, thread는 자신이 획득한 객체에 대한 다른 synchronized block에도 진입 가능하고 이를 재진입이라고 함  
아래의 예시에서 outer(), inner() 모두 synchronized로 선언되어 있음. 어떤 thread가 outer()를 호출하면, 그 안의 inner()를 마음대로 호출 가능. 두 method의 synchronized block은 this, 즉 객체에 대한 동기화를 의미하기 때문
~~~java
public class Reentrant{

  public synchronized outer(){
    inner();
  }

  public synchronized inner(){
    //do something
  }
}
~~~
#### Lock class(재진입 불가능)
아래의 예시에서는 재진입이 불가능. outer()를 호출한 thread는 inner() method 안의 lock.lock()에서 blocked 되기 때문. 이는 lock() method를 보면 그 이유를 알 수 있음  
lock() method에서는 isLocked를 확인하는 조건문이 있는데 이미 outer() method에서 isLocked를 true로 설정했기 때문에 wait()이 호출될 수밖에 없음
~~~java
public class Reentrant2{

  Lock lock = new Lock();

  public outer(){
    lock.lock();
    inner();
    lock.unlock();
  }

  public synchronized inner(){
    lock.lock();
    //do something
    lock.unlock();
  }
}
~~~
#### Lock class 수정(재진입 가능)
Lock class를 재진입 가능한 lock으로 만들기 위해 다음과 같은 수정이 필요함. while문 조건을 보면, lock이 걸리지 않았거나 현재 thread가 lock을 건 thread와 동일하면 while문 내부 코드가 실행되지 않음. 즉, 현재 thread가 lock을 건 thread일 때는, wait()을 호출하지 않고 재진입할 수 있도록 하는 것
~~~java
public class Lock{

  boolean isLocked = false;
  Thread  lockedBy = null;
  int     lockedCount = 0;

  public synchronized void lock()
  throws InterruptedException{
    Thread callingThread = Thread.currentThread();
    while(isLocked && lockedBy != callingThread){
      wait();
    }
    isLocked = true;
    lockedCount++;
    lockedBy = callingThread;
  }


  public synchronized void unlock(){
    if(Thread.curentThread() == this.lockedBy){
      lockedCount--;

      if(lockedCount == 0){
        isLocked = false;
        notify();
      }
    }
  }

  ...
}
~~~
### 4) finally 절에서의 unlock() 호출
lock을 이용해 critical section을 보호할 때는 critical section에서 예외가 발생할 수 있음을 고려해야 함. finally절에서 unlock()을 호출해줌으로써 다른 thread가 lock을 걸 수 있도록 해야 함
~~~java
lock.lock();
try{
  //do critical section code, which may throw exception
} finally {
  lock.unlock();
}
~~~

# 11. read/write locks
### 1) 개념
여러 thread가 동일한 자원에 대해 읽기 작업을 수행해도 문제가 발생하지 않지만, 한 thread가 쓰기 작업을 수행하면 다른 어떤 thread도 읽기/쓰기 작업을 수행해서는 안 됨. 따라서 다수의 읽기-하나의 쓰기를 가능케 하기 위해 읽기/쓰기 lock이 필요  
- 읽기 접근 조건 : 쓰기 작업을 수행 중인 thread가 없고 쓰기 접근을 요청한 thread도 없을 때
- 쓰기 접근 조건 : 읽기/쓰기 작업을 수행 중인 thread가 없을 때
- 쓰기 접근이 읽기 접근보다 중요하다고 가정 (대부분의 요청이 읽기 접근인 상태에서 쓰기 접근에 높은 우선순위를 부여하지 않으면, starvation 발생 가능)
#### read/write lock 구현
unlockRead(), unlockWrite()에서 notify()가 아닌 notifyAll()을 호출하는 이유
1. 다수의 thread들이 읽기 접근 대기 중이고 쓰기 접근 요청은 없는 경우, 단 한 번의 unlockWrite() 호출로 대기 중인 모든 thread를 깨워 읽기 접근을 허용할 수 있음
2. 읽기/쓰기 접근 대기 중인 다수의 thread가 있을 때, notify()가 호출되면, 읽기 접근 대기 중인 thread만 깨어날 수 있음. 그런데 쓰기 대기 중인 thread가 있기 때문에 깨어난 thread는 다시 대기 상태로 돌아가고 아무 일도 일어나지 않음. 이러한 현상을 방지하기 위해 notifyAll() 호출을 통해 모든 대기 중 thread를 깨우고 thread들이 각자 접근 권한을 획득할 수 있는지 확인하도록 하는 것
~~~java
public class ReadWriteLock{

  private int readers       = 0;
  private int writers       = 0;
  private int writeRequests = 0;

  public synchronized void lockRead() throws InterruptedException{
    while(writers > 0 || writeRequests > 0){
      wait();
    }
    readers++;
  }

  public synchronized void unlockRead(){
    readers--;
    notifyAll();
  }

  public synchronized void lockWrite() throws InterruptedException{
    writeRequests++;

    while(readers > 0 || writers > 0){
      wait();
    }
    writeRequests--;
    writers++;
  }

  public synchronized void unlockWrite() throws InterruptedException{
    writers--;
    notifyAll();
  }
}
~~~
### 2) 읽기/쓰기 lock 재진입
위의 ReadWriteLock class는 재진입 불가능. 다음의 경우를 생각해보면,
1. thread1이 읽기 접근 획득
2. thread2가 쓰기를 요청하지만 thread1이 획득한 읽기 접근 획득에 의해 blocked
3. thread1이 다시 읽기 접근 요청(재진입), 그러나 thread2의 쓰기 요청에 의해 blocked  

이 상황에서 Deadlock과 유사한 상황 발생. 읽기/쓰기 접근을 요청하는 모든 thread가 권한 획득 불가능
#### 읽기 재진입
읽기 접근을 획득할 수 있거나(쓰기 접근 획득한 thread나 쓰기 접근 요청 thread가 없을 때) 이미 읽기 접근을 획득한 경우에 thread의 읽기 재진입은 허용됨. thread의 읽기 접근 획득 여부를 판단하기 위해 읽기 접근을 획득한 각 thread로의 참조를 Map에 저장
~~~java
public class ReadWriteLock{

  private Map<Thread, Integer> readingThreads = new HashMap<Thread, Integer>();

  private int writers        = 0;
  private int writeRequests  = 0;

  public synchronized void lockRead() throws InterruptedException{
    Thread callingThread = Thread.currentThread();
    while(! canGrantReadAccess(callingThread)){
      wait();                                                                   
    }

    readingThreads.put(callingThread, (getReadAccessCount(callingThread) + 1));
  }


  public synchronized void unlockRead(){
    Thread callingThread = Thread.currentThread();
    int accessCount = getAccessCount(callingThread);
    if(accessCount == 1){ readingThreads.remove(callingThread); }
    else { readingThreads.put(callingThread, (accessCount -1)); }
    notifyAll();
  }


  private boolean canGrantReadAccess(Thread callingThread){
    if(writers > 0)            return false;
    if(isReader(callingThread) return true;
    if(writeRequests > 0)      return false;
    return true;
  }

  private int getReadAccessCount(Thread callingThread){
    Integer accessCount = readingThreads.get(callingThread);
    if(accessCount == null) return 0;
    return accessCount.intValue();
  }

  private boolean isReader(Thread callingThread){
    return readingThreads.get(callingThread) != null;
  }

}
~~~
#### 쓰기 재진입
lockWrite() method를 보면, 쓰기 재진입은 해당 thread가 이미 쓰기 접근을 소유한 경우에만 허용
~~~java
public class ReadWriteLock{

    private Map<Thread, Integer> readingThreads = new HashMap<Thread, Integer>();

    private int writeAccesses    = 0;
    private int writeRequests    = 0;
    private Thread writingThread = null;

  public synchronized void lockWrite() throws InterruptedException{
    writeRequests++;
    Thread callingThread = Thread.currentThread();
    while(! canGrantWriteAccess(callingThread)){
      wait();
    }
    writeRequests--;
    writeAccesses++;
    writingThread = callingThread;
  }

  public synchronized void unlockWrite() throws InterruptedException{
    writeAccesses--;
    if(writeAccesses == 0){
      writingThread = null;
    }
    notifyAll();
  }

  private boolean canGrantWriteAccess(Thread callingThread){
    if(hasReaders())             return false;
    if(writingThread == null)    return true;
    if(!isWriter(callingThread)) return false;
    return true;
  }

  private boolean hasReaders(){
    return readingThreads.size() > 0;
  }

  private boolean isWriter(Thread callingThread){
    return writingThread == callingThread;
  }
}
~~~
#### 읽기에서 쓰기로의 재진입
읽기 접근 thread가 쓰기 접근을 획득해야 하는 경우, 단 하나의 읽기 접근 thread만 쓰기 접근 획득 가능. isOnlyReader() method를 통해 확인
~~~java
public class ReadWriteLock{

    private Map<Thread, Integer> readingThreads = new HashMap<Thread, Integer>();

    private int writeAccesses    = 0;
    private int writeRequests    = 0;
    private Thread writingThread = null;

  public synchronized void lockWrite() throws InterruptedException{
    writeRequests++;
    Thread callingThread = Thread.currentThread();
    while(! canGrantWriteAccess(callingThread)){
      wait();
    }
    writeRequests--;
    writeAccesses++;
    writingThread = callingThread;
  }

  public synchronized void unlockWrite() throws InterruptedException{
    writeAccesses--;
    if(writeAccesses == 0){
      writingThread = null;
    }
    notifyAll();
  }

  private boolean canGrantWriteAccess(Thread callingThread){
    if(isOnlyReader(callingThread))    return true;
    if(hasReaders())                   return false;
    if(writingThread == null)          return true;
    if(!isWriter(callingThread))       return false;
    return true;
  }

  private boolean hasReaders(){
    return readingThreads.size() > 0;
  }

  private boolean isWriter(Thread callingThread){
    return writingThread == callingThread;
  }

  private boolean isOnlyReader(Thread thread){
      return readers == 1 && readingThreads.get(callingThread) != null;
      }
  
}
~~~
#### 쓰기에서 읽기로의 재진입
쓰기 접근을 보유한 thread는 언제나 읽기 접근이 가능해야 함. 다음은 canGrantReadAccess() method 수정된 것
~~~java
public class ReadWriteLock{

    private boolean canGrantReadAccess(Thread callingThread){
      if(isWriter(callingThread)) return true;
      if(writingThread != null)   return false;
      if(isReader(callingThread)  return true;
      if(writeRequests > 0)       return false;
      return true;
    }
}
~~~
### 3) finally 절에서의 unlock() 호출
여기서도 마찬가지로 critical section에서의 exception 발생에 대비해 finally절에서 readUnlock(), writeUnlock()을 호출해야 함
~~~java
lock.lockWrite();
try{
  //do critical section code, which may throw exception
} finally {
  lock.unlockWrite();
}
~~~
# 12. Semaphores
### 1) 개념
semaphore는 lock과 마찬가지로 thread가 신호 실종을 방지하기 위한 신호를 보내거나 critical section을 보호하는 등의 목적을 위해 사용되는 thread synchronization 도구
- take() : Semaphore 내부에 저장된 signal 전송
- release() : signal 기다림. signal을 받으면, signal flag를 false로 바꾸고 exit 
~~~java
public class Semaphore {
  private boolean signal = false;

  public synchronized void take() {
    this.signal = true;
    this.notify();
  }

  public synchronized void release() throws InterruptedException{
    while(!this.signal) wait();
    this.signal = false;
  }
}
~~~
### 2) signaling을 위한 semaphore
~~~java
Semaphore semaphore = new Semaphore();

SendingThread sender = new SendingThread(semaphore);

ReceivingThread receiver = new ReceivingThread(semaphore);

receiver.start();
sender.start();
~~~
~~~java
public class SendingThread {
  Semaphore semaphore = null;

  public SendingThread(Semaphore semaphore){
    this.semaphore = semaphore;
  }

  public void run(){
    while(true){
      //do something, then signal
      this.semaphore.take();

    }
  }
}
public class RecevingThread {
  Semaphore semaphore = null;

  public ReceivingThread(Semaphore semaphore){
    this.semaphore = semaphore;
  }

  public void run(){
    while(true){
      this.semaphore.release();
      //receive signal, then do something...
    }
  }
}
~~~
### 3) Counting semaphore
위의 예시에서는 semaphore에서 take() 호출로 발생한 signal 수를 세지 않음. counting semaphore는 이 수를 셈
~~~java
public class CountingSemaphore {
  private int signals = 0;

  public synchronized void take() {
    this.signals++;
    this.notify();
  }

  public synchronized void release() throws InterruptedException{
    while(this.signals == 0) wait();
    this.signals--;
  }
}
~~~
### 4) bounded semaphore
counting semaphore의 경우, signal 수의 최대치에 대한 제한이 없기 때문에 bounded semaphore에서는 최댓값 설정. take()를 보면, signal 수가 최댓값에 이르면 호출 thread는 blocked. release()가 호출된 이후에야 signal 전송 가능
~~~java
public class BoundedSemaphore {
  private int signals = 0;
  private int bound   = 0;

  public BoundedSemaphore(int upperBound){
    this.bound = upperBound;
  }

  public synchronized void take() throws InterruptedException{
    while(this.signals == bound) wait();
    this.signals++;
    this.notify();
  }

  public synchronized void release() throws InterruptedException{
    while(this.signals == 0) wait();
    this.signals--;
    this.notify();
  }
}
~~~
### 5) semaphore를 lock으로 사용
signal 최대치가 1인 bounded semaphore를 이용해 lock으로 사용. signal를 주고 받기 위해 semaphore를 사용할 때와는 달리, take()와 release() method는 같은 thread에 의해 호출됨. 한 thread만이 semaphore를 획득할 수 있기 때문에 take()를 호출하는 다른 thread들은 release() 호출 전까지 block 됨  
이처럼 bounded semaphore를 이용해 어떤 영역으로 동시에 진입 가능한 thread 수를 제한할 수 있음
~~~java
BoundedSemaphore semaphore = new BoundedSemaphore(1);
...
semaphore.take();

try{
  //critical section
} finally {
  semaphore.release();
}
~~~   
# 13. blocking queues
### 1) 개념
blocking queue란, 다음과 같은 상황에 thread를 대기하도록 하는 queue이다. 
1. queue에서 element를 빼려고 했는데 queue가 비어있는 경우
2. queue에 element를 넣으려고 했는데 queue가 꽉 찬 경우  

blocking queue를 사용하면 처리할 수 있는 양보다 훨씬 많은 작업이 생겨 부하가 걸리는 상황에서 작업량을 조절해 애플리케이션이 안정적으로 동작하도록 유도할 수 있음

![blocking queue](https://media.oss.navercorp.com/user/16758/files/0e8e4880-360a-11ea-9b33-6a6b69afa9ee)
### 2) 구현
아래의 예시에서 enqueue(), dequeue()는 synchronized method이므로 실행을 위해서는 BlockingQueue에 대한 lock 필요. 다음은 queue가 가득찬 상황에서 enqueue와 dequeue의 실행 과정
1. thread1은 enqueue를 위해 대기 중, thread2는 dequeue 호출
2. thread2는 List에서 객체를 꺼내기 전에 notifyAll() 호출
3. notifyAll()에 의해 thread1 깨어났지만 lock은 thread2가 가지고 있기 때문에 다시 대기
4. thread2가 list에서 객체를 꺼내고 lock 해제
5. thread1이 lock을 획득해서 실행 재개. wait()에서 멈췄으니 while문 조건 체크. queue가 꽉 차지 않았기 때문에 enqueue 실행  

~~~java
public class BlockingQueue {

  private List queue = new LinkedList();
  private int  limit = 10;

  public BlockingQueue(int limit){
    this.limit = limit;
  }

  public synchronized void enqueue(Object item) throws InterruptedException  {
    while(this.queue.size() == this.limit) {
      wait();
    }
    if(this.queue.size() == 0) {
      notifyAll();
    }
    this.queue.add(item);
  }

  public synchronized Object dequeue() throws InterruptedException{
    while(this.queue.size() == 0){
      wait();
    }
    if(this.queue.size() == this.limit){
      notifyAll();
    }

    return this.queue.remove(0);
  }
}
~~~
# 14. Thread Pools
### 1) 개념
thread pool은 동시에 가동하는 thread수에 제한을 둘 때 사용. 새 thread를 생성하는 데 overhead가 발생할 뿐만 아니라 각 thread의 stack을 위한 memory가 할당되어야 하기 때문에 작업을 실행할 때마다 새 thread를 생성하는 대신, thread pool에 작업을 넘기는 방법을 사용함  
thread pool에서 작업은 내부적으로 blocking queue에 저장되며, thread pool의 thread들은 여기서 작업을 빼서 실행
### 2) 구현
thread pool 구현은 두 부분으로 나뉨. ThreadPool class는 thread pool 사용을 위한 공용 interface이고, PoolThread class는 작업을 실행하기 위한 thread 구현  
- 작업을 실행하기 위해서는 ThreadPool.execute(Runnable r) 호출. 이 Runnable은 내부 blocking queue에 삽입되고, 작업 thread가 가져가기를 기다림
- PoolThread.run()을 보면, runnable이 queue에서 빠져나와 실행됨. 실행이 완료되면 PoolThread는 사용자에 의해 thread pool이 종료될 때까지 loop를 돌며 queue에 실행할 작업이 있는지 계속 확인
- thread pool을 정지시키기 위해서는 ThreadPool.stop() 호출. isStopped 변수를 통해 정지되었음을 표시하고, 작업 thread 각각에 doStop()을 호출해 더이상 새 작업을 실행하지 않도록 함
- PoolThread.doStop()을 보면, this.interrupt() 호출됨. 이 호출을 통해 taskQueue.dequeue() 호출에 의해 대기 상태였던 thread들의 대기 상태를 풀고, InterruptedException과 함께 dequeue() 호출을 빠져나가도록 함. while loop의 조건문에서 isStopped 값을 확인하는데 thread pool이 정지되어 그 값은 true이므로 PoolThread.run()은 종료되고 thread는 죽음
#### Thread pool : thread pool 사용을 위한 공용 interface
~~~java
public class ThreadPool {

    private BlockingQueue taskQueue = null;
    private List<PoolThread> threads = new ArrayList<PoolThread>();
    private boolean isStopped = false;

    public ThreadPool(int noOfThreads, int maxNoOfTasks){
        taskQueue = new BlockingQueue(maxNoOfTasks);

        for(int i=0; i<noOfThreads; i++){
            threads.add(new PoolThread(taskQueue));
        }
        for(PoolThread thread : threads){
            thread.start();
        }
    }

    public synchronized void  execute(Runnable task) throws Exception{
        if(this.isStopped) throw
            new IllegalStateException("ThreadPool is stopped");

        this.taskQueue.enqueue(task);
    }

    public synchronized void stop(){
        this.isStopped = true;
        for(PoolThread thread : threads){
           thread.doStop();
        }
    }

}
~~~
#### PoolThread class : 작업을 실행하기 위한 thread
~~~java
public class PoolThread extends Thread {

    private BlockingQueue taskQueue = null;
    private boolean       isStopped = false;

    public PoolThread(BlockingQueue queue){
        taskQueue = queue;
    }

    public void run(){
        while(!isStopped()){
            try{
                Runnable runnable = (Runnable) taskQueue.dequeue();
                runnable.run();
            } catch(Exception e){
                //log or otherwise report exception,
                //but keep pool thread alive.
            }
        }
    }

    public synchronized void doStop(){
        isStopped = true;
        this.interrupt(); //break pool thread out of dequeue() call.
    }

    public synchronized boolean isStopped(){
        return isStopped;
    }
}
~~~

# 15. Compare & Swap
### 1) 개념
compare & swap은 동시성 알고리즘을 설계할 때 사용하는 기술로, 어떤 변수의 예상 값과 실제 값을 비교해 같으면 변수의 값을 새로운 값으로 바꾸는 것
### 2) 어디에 쓰이는가?
check-act 패턴이란, 변수의 값을 확인하여 이 값을 전제로 다음 동작을 수행하는 것인데, 동시성 알고리즘에서 많이 쓰임
#### check-act 패턴 예시(원자성 보장X)
아래의 예시에서 lock()은 locked의 값을 확인해(check) false이면 locked를 true로 바꾸고 true를 반환. 그러나 다수의 thread가 MyLock instance에 접근하면, 동기화되어 있지 않기 때문에 문제 발생  
따라서 multi-thread 어플리케이션에서 check-act 연산이 제대로 수행되려면 연산의 원자성이 필요. 즉, check-act의 동작 사이에 다른 thread의 간섭을 받지 않아야 함
~~~java
class MyLock {

    private boolean locked = false;

    public boolean lock() {
        if(!locked) {
            locked = true;
            return true;
        }
        return false;
    }
}
~~~
#### check-act 예시(원자성 보장)
synchronized keyword를 통해 lock()은 원자성을 갖게 됨
~~~java
class MyLock {

    private boolean locked = false;

    public synchronized boolean lock() {
        if(!locked) {
            locked = true;
            return true;
        }
        return false;
    }
}
~~~
### 3) 원자적 연산으로서의 compare-swap
다음은 java.util.concurrent package의 AtomicBoolean class를 사용해 lock() 구현한 것. 이 class는 AtomicBoolean instance의 값을 예상 값과 비교하여 두 값이 일치하면 실제 값을 새 값으로 설정하는 compareAndSet() method를 가짐
~~~java
public static class MyLock {
    private AtomicBoolean locked = new AtomicBoolean(false);

    public boolean lock() {
        return locked.compareAndSet(false, true);
    }

}
~~~

# 16. 동기화 도구 간 비교
### 1) volatile keyword
- 여러 thread 중 하나만 쓰기 작업을 하고 나머지 thread들은 읽기 작업만을 하는 경우에만 사용 가능 
- volatile 변수의 읽기/쓰기는 main memory를 이용하기 때문에 CPU cache를 이용하 때보다 많은 비용이 듦
- 따라서, volatile keyword는 변수의 가시성 보장이 반드시 필요한 경우에만 사용되어야 함
### 2) Atomic~~ vs synchronized
아래의 예시에서는 AtomicInteger의 값을 증가시키는 데 걸리는 시간과 synchronized block 내에서 int값을 증가시키는 데 걸리는 시간을 비교. AtomicInteger가 훨씬 빠르게 동작하는 것을 알 수 있음 
~~~java
static final Object LOCK1 = new Object();
static final Object LOCK2 = new Object();
static int i1 = 0;
static int i2 = 0;
static final AtomicInteger ai1 = new AtomicInteger();
static final AtomicInteger ai2 = new AtomicInteger();

public static void main(String... args) throws IOException {
    for(int i=0;i<5;i++) {
        testSyncInt();
        testAtomicInt();
    }
}

private static void testSyncInt() {
    long start = System.nanoTime();
    int runs = 10000000;
    for(int i=0;i< runs;i+=2) {
        synchronized (LOCK1) {
            i1++;
        }
        synchronized (LOCK2) {
            i2++;
        }
    }
    long time = System.nanoTime() - start;
    System.out.printf("sync + incr: Each increment took an average of %.1f ns%n", (double) time/runs);
}

private static void testAtomicInt() {
    long start = System.nanoTime();
    int runs = 10000000;
    for(int i=0;i< runs;i+=2) {
        ai1.incrementAndGet();
        ai2.incrementAndGet();
    }
    long time = System.nanoTime() - start;
    System.out.printf("incrementAndGet: Each increment took an average of %.1f ns%n", (double) time/runs);
}
~~~
Output:
~~~
sync + incr: Each increment took an average of 32.4 ns
incrementAndGet: Each increment took an average of 20.6 ns
sync + incr: Each increment took an average of 31.4 ns
incrementAndGet: Each increment took an average of 12.9 ns
sync + incr: Each increment took an average of 29.6 ns
incrementAndGet: Each increment took an average of 12.9 ns
sync + incr: Each increment took an average of 35.1 ns
incrementAndGet: Each increment took an average of 16.6 ns
sync + incr: Each increment took an average of 29.9 ns
incrementAndGet: Each increment took an average of 13.0 ns
~~~
### 3) lock vs synchronized
 parameters | lock framework | synchronized |
------------|----------------|--------------| 
across methods | method1에서 lock()한 후에 method2에서 unlock() 가능 | 불가능
try to acquire lock | trylock(timeout) method는 가능한 경우에만 자원에 lock 부여 | 불가능
fair lock management | 오래 기다린 thread에게 lock 넘겨주는 것 가능 | 불가능
list of waiting threads | waiting threads 목록 확인 가능 | 불가능
release of lock in exceptions | critical section내의 method에서 예외가 발생하면, unlock() 실행되지 않음 | synchronized는 lock release


# 17. Java ExecutorService
### 1) Task Delegation
아래의 도식은 thread가 비동기적 실행을 위해 ExecutorService에게 task를 위임하는 것을 나타냄. thread가 ExecutorService에게 task를 위임하고 나면, thread는 그 위임한 task의 실행과는 별개로 자신의 일을 계속 함  
![task delegation](https://media.oss.navercorp.com/user/16758/files/f19b7600-37bf-11ea-867e-1dd053fe275f)

### 2) 예시
아래 예시의 동작 순서는 다음과 같음
1. ExecutorService가 Executors.newFixedThreadPool() method에 의해 생성됨. task를 실행하는 10개의 thread로 이뤄진 thread pool을 생성
2. execute()에 Runnable을 anonymous implementation. 이를 통해 Runnable은 ExecutorService 내의 thread들 중 하나에 의해 실행됨  

~~~java
ExecutorService executorService = Executors.newFixedThreadPool(10);

executorService.execute(new Runnable() {
    public void run() {
        System.out.println("Asynchronous task");
    }
});

executorService.shutdown();
~~~
### 3) ExecutorService Implementations
ExecutorService는 interface이기 때문에 이를 사용하기 위해서는 implement 해야 하고 다음은 그 두 종류
* ThreadPoolExecutor
* ScheduledThreadPoolExecutor  

### 4) ExecutorService 사용법
#### Execute Runnable
비동기적으로 작업을 실행하는데, 실행한 Runnable의 결과를 얻을 수 있는 방법이 없음. 이를 위해선 Callable을 사용해야 함
~~~java
ExecutorService executorService = Executors.newSingleThreadExecutor();

executorService.execute(new Runnable() {
    public void run() {
        System.out.println("Asynchronous task");
    }
});

executorService.shutdown();
~~~
#### Submit Runnable
execute와 유사하지만, Future 객체를 return. 이를 통해 Runnable이 제대로 완료되었는지 확인 가능
~~~java
Future future = executorService.submit(new Runnable() {
    public void run() {
        System.out.println("Asynchronous task");
    }
});

future.get();  //returns null if the task has finished correctly.
~~~
#### Submit Callable
submit Runnable과 비슷하지만, 결과 값을 return
~~~java
Future future = executorService.submit(new Callable(){
    public Object call() throws Exception {
        System.out.println("Asynchronous Callable");
        return "Callable Result";
    }
});

System.out.println("future.get() = " + future.get());
~~~
Output:
~~~
Asynchronous Callable
future.get() = Callable Result
~~~

### 5) Runnable vs Callable
#### 공통점
- thread나 ExecutorService에 의해 동시에 실행될 수 있는 task를 나타내는 interface
- 하나의 method만 가짐
#### 차이점
- Runnable의 함수 run()은 아무것도 반환하지 않는 반면, Callable의 함수 call()은 Object를 반환할 수 있음
- run()과 다르게 call()은 exception을 throw 가능
- 따라서 ExecutorService에게 task를 주고 결과를 받고 싶다면 Callable을, 받지 않아도 된다면 Runnable을 사용하면 됨
#### Runnable interface declaration
~~~java
public interface Runnable {
    public void run();
}
~~~
#### Callable interface declaration
~~~java
public interface Callable{
    public Object call() throws Exception;
}
~~~

### 6) ExecutorService Shutdown
ExecutorService 사용이 완료되었으면, thread가 더이상 실행되지 않도록 닫아줘야 함. application내의 main()에 의해 실행된 main thread가 application 외부로 빠져도, 실행 중인 ExecutorService가 잇으면 application이 계속해서 실행됨. 즉, ExecutorService 내에서 실행 중인 thread가 JVM이 끝나지 못하게 함
#### shutdown()
ExecutorService 내의 thread를 끝내기 위해서 shutdown() 호출. ExecutorService가 곧바로 끝나는 것은 아니고 새로운 task를 더이상 받지 않고 모든 thread가 현재 task를 마치면 끝남. shutdown()이 호출되기 전에 ExecutorService에 제출된 task들은 모두 실행됨.
~~~java
executorService.shutdown();
~~~
#### shutdownNow()
ExecutorService를 곧바로 끝내기 위해서는 shutdownNow() 호출. 실행 중인 task도 모두 멈추게 하고 끝냄. 
~~~java
executorService.shutdownNow();
~~~
#### awaitTermination()
awaitTermination()은 ExecutorService가 완전히 끝나기 전에는 이를 호출하는 thread를 block
~~~java
executorService.shutdown();

executorService.awaitTermination();
~~~


# 18. ThreadPoolExecutor
### 1) 개념
ThreadPoolExecutor는 ExecutorService interface의 implementation으로, 주어진 task(Callable 또는 Runnable)를 내부의 thread들을 이용해 수행함. ThreadPoolExecutor는 다양한 개수의 thread를 가질 수 있는데 pool 안에 있는 thread 수는 다음 세 변수를 통해 결정됨
* corePoolSize  
  * target size로, 실행할 task가 없어도 이 size로 유지하고자 함
  * 만약 corePoolSize보다 적은 수의 thread들이 thread pool에 생성되어 있다면, idle thread가 있어도 새로운 thread를 생성
  * work queue가 꽉 찬 상태가 아니라면 새로운 thread를 생성하지도 않음
* maximumPoolSize  
  * 동시에 active 상태인 thread의 최대 개수
* keepalive time
  * keep-alive time보다 오래 idle 상태인 thread는 제거될 thread 후보가 되고 현재 pool size가 core size보다 크면 종료됨

![threadpoolexecutor](https://user-images.githubusercontent.com/41356074/93659643-7262ee00-fa82-11ea-8335-1fb6b79c2e5c.jpg)

### 2) Creating a ThreadPoolExecutor
다음과 같이 생성할 수 있지만, 모든 매개변수를 정해야 하는 것이 아니면 매개변수들 중 일부만 설정해서 생성할 수 있음
~~~java
int  corePoolSize  =    5;
int  maxPoolSize   =   10;
long keepAliveTime = 5000;

ExecutorService threadPoolExecutor =
        new ThreadPoolExecutor(
                corePoolSize,
                maxPoolSize,
                keepAliveTime,
                TimeUnit.MILLISECONDS,
                new LinkedBlockingQueue<Runnable>()
                );
~~~
keep-alive time과 core pool size를 적절히 조절함으로써 idle thread가 소유하던 자원을 되찾게 할 수 있음. 반대로 나중에 thread가 더 필요할 때는 이렇게 idle thread를 없앤 것이 latency를 유발하는 문제가 될 수 있기 때문에 일종의 trade-off 문제 

### 3) newFixedThreadPool vs newCachedThreadPool
#### 개념
- newFixedThreadPool : core pool size와 maximum pool size를 같게 설정
- newCachedThreadPool : maximum pool size는 Integer.MAX_VALUE로, core pool size는 0, keep-alive time은 1분으로 설정해서, thread pool size가 무한정으로 커질 수 있지만 요구가 줄어들면 그 size가 작아짐
#### 비교
- newCachedThreadPool factory가 일반적으로 fixed thread pool보다 나은 성능을 보임
- newCachedThreadPool이 효과적인 경우는 many short-lived asynchronous task를 실행하는 프로그램일 때(e.g. small program / lightly loaded server) 실행을 위한 호출에서, 이전에 만들어진 thread를 다시 사용할 수도 있음 
- fixed size thread pool이 더 효과적인 경우는, 자원 관리 목적으로 동시에 동작하는 task의 수를 제한해야 할 때(e.g. heavily loaded server) 

### 4) Managing Queued Tasks
#### 문제
제한 없는 thread 생성은 여러 가지 문제를 유발하기 때문에 fixed-sized thread pool을 이용하는 것. 그러나 만약 새로운 요청이 들어오는 속도가 이를 처리하는 속도보다 빠르면, 그 요청들은 queue에 쌓이게 됨. thread pool을 통해 thread 자체를 queue에 쌓지 않고 runnable을 queue에 쌓기 때문에 훨씬 효율적이지만, 그래도 자원 고갈의 위험은 남아있음  
queue는 일시적으로 task가 많아지는 것을 완화하는 데 도움이 될 수 있지만, task가 그 이상으로 빠르게 들어오면, memory 고갈을 피하기 위해 도착 속도를 조절해야 함. task queue가 계속 증가하면, memory 고갈 전부터 이미 반응 속도는 계속 나빠졌을 것 
#### ThreadPoolExecutor의 해결책
ThreadPoolExecutor는 실행을 기다리는 task들을 갖고 있는 BlockingQueue를 지원함. task queing에는 세 가지 방법이 이용됨
1. unbounded queue
newFixedThreadPool 또는 newSingleThreadExecutor의 default queue는 unbounded queue인 LinkedBlockingQueue. 모든 worker thread가 바쁜 상태이면, task가 queue에 쌓이는데, 만약 task가 실행되는 것보다 도착하는 것이 빠르면 queue가 무한정 늘어남
2. bounded queue
더 안정적인 자원 관리 전략은 ArrayBlockingQueue/LinkedBlockingQueue/Priority-BlockingQueue와 같은 bounded queue를 사용하는 것. 자원 고갈 문제는 예방할 수 있지만 queue가 꽉 찼는데 새로운 task가 들어왔을 때는 어떻게 처리할 지를 정해줘야 함.(이 문제는 saturation policy를 이용) bounded work queue를 이용할 때는, queue size와 pool size를 함께 정해야 함. 예를 들어, 작은 pool과 큰 queue를 연결하면, throughput은 제한하는 대신 메모리 사용량, CPU 사용량, context switching 비용 등을 줄일 수 있음
3. synchronous handoff
매우 크거나 크기 제한이 없는 pool에서는, SynchronousQueue를 이용해 queuing을 생략하고 worker thread에게 바로 task를 전달할 수 있음. SynchronousQueue는 queue가 아니지만, thread 사이의 task 전달을 담당하는 mechanism. SynchronousQueue에 element를 넣기 위해서는 다른 thread가 task를 전달 받을 준비가 된 상태여야 함. 만약 기다리는 thread가 없고 현재 pool size가 maximum보다 작다면, Thread-Pool Executor은 새로운 thread를 생성하거나 saturation policy에 의해 task가 거부될 수 있음. 이렇게 direct handoff를 사용하는 것이 효율적인 이유는 task를 실행시킬 thread에게 바로 전달함으로써 task가 queue에 저장되고 이를 thread가 꺼내가는 과정을 건너뛸 수 있기 때문. SynchronousQueue는 pool size에 제한이 없거나 초과되는 task는 거절해도 될 때만 실용적인 방식. newCachedThreadPool factory가 SynchronousQueue를 사용함  

#### task 순서
LinkedBlockingQueue나 ArrayBlockingQueue는 FIFO queue이기 때문에 들어온 순서대로 task가 실행됨. task 실행 순서를 조절하기 위해서는 PriorityBlockingQueue를 사용

### 5) Saturation Policies
bounded work queue가 꽉 차면 saturation policy 작용

### 6) Thread Factories
thread pool이 thread를 생성해야 할 때는, thread factory 이용. default thread factory는 특별한 설정 없이 new, nondaemon thread를 생성함. thread factory를 특정하는 것은 pool thread의 설정을 사용자 정의할 수 있게 하는 것. ThreadFactory는 newThread라는 하나의 method를 가지고 이 method는 thread pool에서 새로운 thread를 생성해야 할 때마다 호출됨
~~~java
public interface ThreadFactory {
    Thread newThread(Runnable r);
} 
~~~
사용자 정의 thread factory를 사용하는 데는 여러 가지 이유가 있을 수 있음 pool thread의 UncaughtExceptionHandler를 특정하거나 Thread class의 instance를 초기화하는 등의 이유로 사용

### 7) Extending ThreadPoolExecutor
ThreadPoolExecutor는 extension을 위해 디자인 되어, subclass들이 beforeExecute, afterExecute, terminate 등을 override 할 수 있음
* beforeExecute, afterExecute는 task를 실행하는 thread에서 호출되어 logging, timing, monitoring, statistics gathering 등에 사용할 수 있음
* afterExecute은 thread에 의해 task가 완료되거나 Exception 발생 시에 호출됨
* terminated는 thread pool이 모든 task를 완료하고 모든 worker thread가 shut down 되는 shutdown process를 완료하면 호출됨. Executor에 할당되었던 자원을 놓거나, statistics gathering을 마치는 등의 작업에 사용됨  

아래의 예시는 Thread Pool에 통계 추가하는 프로그램. task의 runtime을 측정하기 위해 beforeExecute는 시작 시간을 기록해서 afterExecute가 접근할 수 있는 변수인 ThreadLocal에 저장. 
~~~java
public class TimingThreadPool extends ThreadPoolExecutor {
	private final ThreadLocal<Long> startTime = new ThreadLocal<Long>();
 	private final Logger log = Logger.getLogger("TimingThreadPool");
 	private final AtomicLong numTasks = new AtomicLong();
 	private final AtomicLong totalTime = new AtomicLong();
 	protected void beforeExecute(Thread t, Runnable r) {
 		super.beforeExecute(t, r);
 		log.fine(String.format("Thread %s: start %s", t, r));
 		startTime.set(System.nanoTime());
 	}
 	protected void afterExecute(Runnable r, Throwable t) {
 		try {
 			long endTime = System.nanoTime();
 			long taskTime = endTime - startTime.get();
 			numTasks.incrementAndGet();
 			totalTime.addAndGet(taskTime);
 			log.fine(String.format("Thread %s: end %s, time=%dns", t, r, taskTime));
 		} finally {
 			super.afterExecute(r, t);
 		}
 	}
 	protected void terminated() {
 		try {
 			log.info(String.format("Terminated: avg time=%dns", totalTime.get() / numTasks.get()));
 		} finally {
 			super.terminated();
 		}
 	}
}
~~~

# 19. how to kill a java thread
### 1) using a flag
여기서는 boolean 변수 대신 AtomicBoolean 변수 사용함으로써 서로 다른 thread가 변수를 설정하고 체크하면서 충돌하는 것을 예방. 그러나, while loop 안의 sleep()이 너무 길게 실행되거나 기다리고 있는 lock이 풀리지 않는다면 문제 발생
~~~java
public class ControlSubThread implements Runnable {
 
    private Thread worker;
    private final AtomicBoolean running = new AtomicBoolean(false);
    private int interval;
 
    public ControlSubThread(int sleepInterval) {
        interval = sleepInterval;
    }
  
    public void start() {
        worker = new Thread(this);
        worker.start();
    }
  
    public void stop() {
        running.set(false);
    }
 
    public void run() { 
        running.set(true);
        while (running.get()) {
            try { 
                Thread.sleep(interval); 
            } catch (InterruptedException e){ 
                Thread.currentThread().interrupt();
                System.out.println(
                  "Thread was interrupted, Failed to complete operation");
            }
            // do something here 
         } 
    } 
}
~~~
### 2) interrupting a thread
interrupt()에서 running flag를 false로 설정하고 worker thread로 하여금 interrupt()를 호출하도록 함. 만약 그 thread가 대기 중이었다면, sleep()에서 InterruptedException과 함께 빠져나감. thread가 다시 loop로 돌아가면 running이 false니까 실행 끝남
~~~java
public class ControlSubThread implements Runnable {
 
    private Thread worker;
    private AtomicBoolean running = new AtomicBoolean(false);
    private int interval;
 
    // ...
 
    public void interrupt() {
        running.set(false);
        worker.interrupt();
    }
 
    boolean isRunning() {
        return running.get();
    }
 
    boolean isStopped() {
        return stopped.get();
    }
 
    public void run() {
        running.set(true);
        while (running.get()) {
            try {
                Thread.sleep(interval);
            } catch (InterruptedException e){
                Thread.currentThread().interrupt();
                System.out.println(
                  "Thread was interrupted, Failed to complete operation");
            }
            // do something
        }
    }
}
~~~


# 20. Thread Pool 적용하기
### 1) implicit couplings between tasks and execution policies
Executor framework는 task 제출과 task 실행을 분리하는 역할. Executor framework가 실행 방법을 정하고 바꾸는 데 상당한 유연성을 제공하지만, 모든 tasks이 모든 실행 방법에 맞는 것은 아님. 다음은 특별한 실행 방법을 필요로 하는 task의 종류
#### dependent tasks
가장 잘 실행되는 task는 다른 task의 결과, 소요 시간 등의 영향을 받지 않는 독립적인 task들. thread pool에서 독립적인 task를 실행할 땐, pool size나 설정을 바꿔도 성능만 달라질 뿐 다른 것이 바뀌지는 않음. 반면, thread pool에서 서로 의존적인 task를 실행하면, liveness problem을 피하기 위해 실행 방법에 일정 제약 조건을 추가해줘야 함
#### response-time-sensitive tasks
오래 실행되어야 하는 task를 single-threaded executor에 보내거나 오래 실행되어야 하는 task 여러 개를 적은 수의 thread를 가진 thread pool에 보내면, 서비스의 반응성이 손상될 수 있음
#### thread pool은 언제 가장 잘 동작하는가? 
thread pool은 task들이 같고 독립적일 때 가장 잘 동작함. long-running tasks와 short-running tasks를 섞는 것은 pool에서의 막힘 현상을 일으킬 수 있고 다른 task에 의존적인 task를 보내는 경우에는 pool 크기에 제한이 없지 않은 이상, deadlock이 발생할 수 있음

### 2) 문제 발생 예시
#### Thread Starvation Deadlock
어떤 task가 다른 task에 의존적이면, deadlock 발생 가능. 예를 들어 single-threaded executor에서 또 다른 task를 같은 executor에 보내고 그 결과를 기다리는 task는 반드시 deadlock 유발. 두 번째 task는 첫 번째 task가 완료되기를 기다리면서 work queue에 있는데 첫 번째 task는 두 번째 task의 결과를 기다리기 때문에 deadlock이 발생하는 것이고 이를 thread starvation deadlock이라고 함
~~~java
public class ThreadDeadLock {
	ExecutorService exec = Executors.newSingleThreadExecutor();
	
	public class RenderPageTask implements Callable<String> {
		public String call() throws Exception {
			Future<String> header, footer;
			header = exec.submit(new LoadFileTask("header.html"));
			footer = exec.submit(new LoadFileTask("footer.html"));
			String page = renderBody();
			// will deadlock -- task waiting for result of subtask
			return header.get() + page + footer.get();
		}
	}
}
~~~
#### long-running tasks
만약 task가 일정 시간 이상을 block하게 되면, deadlock이 발생하지 않더라도 반응성 면에서 문제가 있을 수 있음. thread pool이 long-running task에 막혀서, short task에 대해서도 오랜 시간이 걸릴 수 있게 됨  
이러한 문제를 해결하기 위해서는 task에 대해 unbounded wait 대신 timed wait을 거는 것. 만약 일정 시간이 지나면, 해당 task를 버리거나 다음에 다시 실행하도록 queue에 다시 넣을 수 있음. 만약 thread pool에 blocked task가 많아지면, timed waiting을 이용하는 것이 좋음 

### 2) Sizing Thread pools
적절한 thread pool의 size를 정하는 것은 정확한 수식에 의해 가능한 것이 아니지만, 너무 크거나 너무 작은 값을 피할 수는 있음. 만약 thread pool이 너무 크면, 부족한 CPU와 메모리 자원을 두고 thread들이 경쟁하게 되고, 너무 작으면 processor 사용 측면에서 비효율적임 
thread pool의 크기를 결정하기 전에 하드웨어, 소프트웨어 전반에 걸쳐 제약사항이 될만한 것들을 찾아봐야 함
- 예를 들어, worker thread가 database에 의존한다면, thread pool은 database의 connection pool 크기가 최대치가 될 것
- 만약 worker thread가 동시에 적은 요청만 처리할 수 있는 external service를 호출한다면 thread pool은 그 service의 처리율의 제약을 받을 것  
고려해야 할 가장 중요한 자원 중 하나는 CPU
~~~java
int numOfCores = Runtime.getRuntime().availableProcessors();
~~~
추가적으로 memory, file handles, socket handles 등을 고려해야 함
#### task 종류에 따른 방법 차이
* compute-intensive task
cpu가 N개인 system은 N+1 개의 thread로 이뤄진 thread pool을 사용할 때 최적의 효율을 보임. compute-intensive thread들도 때때로 page fault가 발생하거나 어떤 이유로 인해 멈출 수 있기 때문에 하나를 추가로 두는 것
* task that includes I/O or other blocking operations
모든 thread가 항상 실행 가능한 것이 아니기 때문에 더 큰 pool을 필요로 함

### 3) Just give me the formula!
Java Concurrency in Practice라는 책에서는 다음과 같은 식을 추천함
~~~
Number of threads = Number of Available Cores * (1 + Wait time / Service time)
~~~
- waiting time : IO 관련 task를 완료하는 데 걸린 시간(e.g. HTTP 응답을 기다리는 데 걸리는 시간). IO 관련 task 뿐만 아니라 monitor lock을 얻기 위해 기다리거나 thread가 WAITING/TIMED_WAITING state에 있는 시간
- service time : 작업 수행하는 데 걸리는 시간(e.g. HTTP 응답을 처리하는 데 걸리는 시간)  
waiting time / service time을 주로 blocking efficient라고 함
#### 예시
computation-intensive task는 0에 가까운 blocking coefficient를 갖기 때문에 식에 따르면 thread는 사용가능한 core수만큼만 만들면 됨. 예를 들어, 어떤 worker thread가 응답을 JSON으로 직렬화하는 등의 작업을 하는 microservice를 호출한다고 함. 이때 response time은 50ms, processing time은 5ms일 때, dual-core CPU에서 작동하는 application은 다음과 같은 식에 따르면 됨
~~~
2 * (1 + 50 / 5) = 22 // optimal thread pool size
~~~
그러나 이러한 예제는 너무 간소화된 것. HTTP connection pool 말고도 JDBC connection등 다른 것을 이용할 수도 있음. 즉, task가 여러 가지라면, 여러 thread pool을 이용해 각각의 작업에 따라 thread 수를 조절하는 것이 좋음

### 4) Little's law
위의 식을 통해 thread pool size의 적절한 크기를 확인했는데, 그러한 parallel worker의 수와 latency/throughput 사이의 관계는 어떻게 될까?
~~~
L = λ * W

L - the number of requests processed simultaneously
λ – long-term average arrival rate (RPS)
W – the average time to handle the request (latency)
~~~
이 식을 통해 미리 지정된 throughput/latency를 처리하기 위해 얼마나 많은 parallel worker가 필요한지 확인할 수 있음. 앞서 들었던 예시에 적용해 보면 다음과 같음
~~~
22 / 0.055 = 400 // the number of requests per second our service can handle with a stable response time
~~~

# 21. Thread와 비용
### 1) context switching
다른 thread 없이 main thread 하나만 스케줄링한다고 하면, main thread는 항상 실행될 것이다. 반대로 CPU 개수보다 실행 중인 thread의 개수가 많다고 하면, 운영체제가 특정 thread의 실행 스케줄을 선점하고 다른 thread가 실행될 수 있도록 스케줄을 잡는다. 이처럼 하나의 thread가 실행되다가 다른 thread가 실행되는 순간 context switching이 일어난다. context switching이 일어나는 상세한 구조를 보면, 먼저 현재 실행 중인 thread의 실행 상태를 보관해두고, 다음 번에 실행되기로 스케줄된 다른 thread의 실행 상태를 다시 읽어들인다.  
thread 스케줄링을 하려면 운영체제와 JVM 내부의 공용 자료 구조를 다뤄야 한다는 문제가 있다. 운영체제와 JVM 역시 프로그램 thread가 사용하는 것과 같은 CPU를 함께 사용하고 있다. 따라서 운영체제나 JVM이 CPU를 많이 사용하면 할수록 실제 프로그램 thread가 사용할 수 있는 CPU의 양이 줄어든다. 물론 context switching에 운영체제와 JVM이 사용하는 CPU 부분만 관련된 건 아니다. context가 변경되면서 다른 thread를 실행하려면 해당 thread가 사용하던 data가 processor의 cache memory에 들어 있지 않을 확률도 높다. 그러면 cache에서 찾지 못한 내용을 다른 저장소에서 찾아와야 하기 때문에 원래 예정된 것보다 느리게 실행되는 셈이다. 이런 경우에 대비하고자 대부분의 thread 스케줄러는 실행 대기 중인 thread가 밀려있다고 해도, 현재 실행 중인 thread에게 최소한의 실행 시간을 보장해주는 정책을 취하고 있다. 그러면 context switching에 들어가는 시간과 비용을 나누는 효과를 볼 수 있고, 그 결과 interrupt 받지 않고 실행할 수 있는 최소한의 시간을 보장받기 때문에 전체적인 성능이 향상되는 효과를 볼 수 있다.  
thread가 실행하다가 lock를 확보하기 위해 대기하기 시작하면, 일반적으로 JVM은 해당 thread를 일시적으로 정지시키고 다른 thread가 실행되도록 한다. 특정 thread가 빈번하게 대기 상태에 들어간다고 하면 thread 별로 할당된 최소 실행 시간조차 사용하지 못한 경우도 있다. 대기 상태에 들어가는 연산을 많이 사용하는 프로그램(blocking IO를 사용하거나 lock 대기 시간이 길거나)은 CPU를 주로 활용하는 프로그램보다 context switching 횟수가 훨씬 많아지고, 따라서 스케줄링 부하가 늘어나면서 전체적인 처리량이 줄어든다.  
unix 시스템의 vmstat, mpstat 명령이나 윈도우 시스템의 perfmon 유틸리티를 사용하면 context switching이 일어난 횟수를 확인할 수 있으며, kernel 수준에서 얼마만큼의 시간을 소모했는지 알아볼 수 있다. kernel 활용도가 10% 넘는 높은 값을 갖고 있다면 스케줄링에 부하가 걸린다는 의미이며, 아마도 application 내부에서 IO 작업이나 lock 관련 동기화 부분 때문에 대기 상태에 들어가는 부분이 원인일 가능성이 높다. 

### 2) ConcurrentHashMap
ConcurrentHashMap의 구현 내용을 살펴보면 가장 많이 사용하는 기능이 현재 map 내부에 갖고 있는 값을 찾아내 가져가는 연산이라고 가정하고 있으며, 따라서 ConcurrentHashMap은 여러 개의 thread에서 get method를 연달아 호출하는 경우에 가장 빠른 속도를 낸다.  
동기화된 HashMap class가 속도가 떨어지는 가장 큰 이유는 물론 map 전체가 하나의 lock으로 동기화되어 있다는 점이고, 따라서 한 번에 단 하나의 thread만이 map을 사용할 수 있다. 또한 ConcurrentHashMap은 대부분의 읽기 연산에는 lock을 걸지 않고 있으며 쓰기 연산과 일부 읽기 연산에는 lock striping을 활용하고 있다. 이런 기법에 힘입어 대두분의 경우 대기 상태에 들어가지 않고도 다수의 thread가 동시에 ConcurrentHashMap의 기능을 사용할 수 있다. 















