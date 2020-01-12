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