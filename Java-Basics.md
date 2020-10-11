# 1. Java 개요
## 1) What is Java programming Language
Java는 concurrent, class 기반, 객체 지향 그리고 가능한 한 적은 구현 의존성을 갖도록 설계된 프로그래밍 언어이다. 이는 어플리케이션 개발자들이 "write once, run anywhere(WORA)", 즉 Java를 지원하는 어떤 플랫폼에서든 다시 컴파일하는 과정 없이 컴파일된 Java 코드를 실행할 수 있도록 한 것이다.

예를 들어, UNIX에서 작성하고 컴파일한 Java 프로그램을 Microsoft Windows, Macintosh 등에서도 소스 코드 수정 없이 바로 실행할 수 있다. WORA는 Java 프로그램을 중간 언어인 bytecode로 컴파일하는 방법으로 가능해진다. bytecode의 형식은 platform-independent하다. 이는 Java Virtual Machine(JVM)이 bytecode를 각 플랫폼에서 실행하는 데 사용되기 때문이다.

![jdk vs jre vs jvm](https://user-images.githubusercontent.com/41356074/95668744-f5272680-0bb2-11eb-8802-e7f230e42d91.jpg)

## 2) JRE vs JDK
- Java Runtime Environment(JRE): Java 프로그램을 실행하는 데 필요한 Java SE 플랫폼의 일부를 포함하고 있으며, end user를 위한 것
- Java Development Kit(JDK): Java compiler, Javadoc, Jar, debugger 등 개발 툴을 포함하는 것으로, 개발자를 위한 것

## 3) Features of Java
- Object Oriented: Java에서는 모든 것이 object로 표현된다. object는 data와 그와 연관된 behavior를 캡슐화한 wrapper의 일종이다. 
- Platform independent: Java로 작성된 프로그램은 먼저 Java compiler에 의해 bytecode로 변환된다. 이 bytecode는 JRE를 가진 어떤 머신에서든 실행 가능하다. 이를 통해 Java 어플리케이션을 platform-independent하게 만들 수 있다. 이는 프로그램이 OS에 맞는 binary로 컴파일되는 C/C++ 어플리케이션과는 다른 점이다.
- Secure: Java 어플리케이션은 system OS와의 상호작용은 거의 하지 않고 JRE에서 실행되기 때문에 다른 언어에 비해 더 안전하다.
- Multithreaded: Java는 여러 task들을 서로 다른 thread가 실행할 수 있도록 지원한다. 모든 task는 OS thread의 time slicing 기법을 사용한다.
- OS Architecture-neutral: Java compiler는 OS 아키텍처 중립적인 class file이나 bytecode를 만들어낸다. 예를 들어, C 프로그래밍에서, 32-bit 아키텍처에서는 int가 2byte를 차지하지만, 64-bit에서는 4byte를 차지한다. 반면, Java 프로그래밍에서는 32-bit, 64-bit 모두에서 4byte를 차지한다.

## 4) Garbage Collection in Java
Java는 자동 garbage collector를 이용하여 object lifecycle 안에서 메모리를 관리한다. 프로그래머는 언제 object를 생성할지 결정하고, Java runtime은 더 이상 쓰이지 않는 object에 대해 메모리를 복원하는 역할을 한다. 어떤 객체에 대한 참조가 더 이상 존재하지 않으면, 그 메모리는 garbage collector에 의해 자동적으로 해제될 수 있는 자격을 얻게 된다.

프로그래머의 코드가 더 이상 필요 없는 객체에 대해 참조를 계속 갖고 있다면(예컨대, 사용 중인 container 안에 더 이상 필요 없는 객체가 있는 경우), 메모리 누수 같은 일이 발생할 수 있다. 더 이상 존재하지 않는 객체에 대한 함수가 호출되면, 'NullPointerException'이 발생된다.

Garbage collection은 언제든 작동한다. 이상적으로는 프로그램이 idle 상태일 때 발생한다. 새로운 객체를 할당할 여유 공간이 heap에 부족할 때 작동하는 것은 보장된다. 그러나 Java에서 명시적으로 메모리를 관리하는 것은 불가능하다.

## 5) Java Hello World Program
~~~java
public class HelloWorldApplication 
{
    public static void main(String[] args) 
    {
        System.out.println("Hello World!");     // Prints Hello World! to the console.
    }
}
~~~
1. Java 소스 파일은 public class 뒤의 이름.java로 지정되어야 한다. 이 파일은 HelloWorldApplication.java이다.
2. 이 파일은 Java compiler에 의해 bytecode로 컴파일 되어야 한다. 이를 통해 HelloWorldApplication.class라는 파일이 생성된다. 이 과정을 거쳐야만 실행될 수 있다.
3. Java 소스 파일은 오직 하나의 public class만 포함할 수 있지만, public access가 아닌 다른 class와 그 class 내부의 public inner class는 여러 개 가질 수 있다.


# 2. Java JDK, JRE and JVM
## 1) Execution of Java Program
![Java Execution Flow](https://user-images.githubusercontent.com/41356074/95671037-578d2080-0bcd-11eb-8b27-8cc290ae3ffd.jpg)

1. Simple.java라는 파일에 Java 소스 코드 작성
2. 프로그램이 bytecode로 컴파일 되어야 한다. Java compiler(Javac)가 소스 코드를 Simple.class 파일로 컴파일 한다.
3. 이 class 파일이 JVM에 의해 어느 플랫폼/OS에서든 실행된다.
4. JVM이 bytecode를 native machine code로 번역해서 이를 실행한다.

## 2) What is JVM?
Java Virtual Machine(JVM)은 Java bytecode를 실행하는 virtual machine이다. 이 bytecode는 .java file을 .class file로 컴파일해서 얻을 수 있고 .class file은 JVM이 해석할 수 있는 bytecode를 포함한다.

JVM은 최신 메모리 모델, garbage collector, adaptive optimizer를 통합하는 많은 고급 기술을 사용해서 Java 어플리케이션에 최적의 성능을 제공한다.

JVM은 client용과 server용이 약간 다르다. Server VM과 Client VM이 비슷하지만, Server VM은 최고 작동 속도를 최대화하기 위해 특별이 조정되었다. 이는 오래 실행 가능한 server 어플리케이션을 위한 것으로, 빠른 시작 시간이나 적은 runtime 메모리 사용보다는 작동 속도를 최대화하는 데 집중한 것이다. 개발자들은 '-client' 또는 '-server'를 통해 원하는 시스템을 선택할 수 있다. 

JVM이 virtual이라고 불리는 이유는 기반 OS나 하드웨어 구조에 종속되지 않는 machine interface를 제공하기 때문이다. 이러한 하드웨어/운영체제에 대한 독립성이 Java program이 가진 WORA의 주춧돌이다.

### 2-1) JVM Architecture
![JVM Architecture](https://user-images.githubusercontent.com/41356074/95671250-87d5be80-0bcf-11eb-85ba-e4c4a23b7dc7.jpg)

