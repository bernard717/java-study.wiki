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

### 2.1 JVM Architecture
![JVM Architecture](https://user-images.githubusercontent.com/41356074/95671250-87d5be80-0bcf-11eb-85ba-e4c4a23b7dc7.jpg)

#### 2.1.1 Class Loader
class loader는 class file들을 load하는 데 사용되는 subsystem이다. 이는 다음의 세 가지 주요 기능을 수행한다.
1. Loading
   * class를 load하기 위해 JVM은 세 종류의 class loader를 가진다. Bootstrap, extension, application class loader.
   * class file을 load할 때, JVM은 임의의 XYZ class의 종속성을 찾아낸다.
   * 먼저 bootstrap class loader는 class를 찾으려고 한다. JRE lib 폴더에 있는 rt.jar file을 스캔한다.
   * 만약 class가 없으면, extension class loader가 jre/lib/ext 폴더에서 class file을 찾는다.
   * 거기에도 없으면, application class loader가 모든 jar file과 환경 변수 CLASSPATH에 있는 모든 class를 검색한다.
   * 이러한 과정을 통해 class를 찾으면 class loader에 의해 class가 load되고, 찾지 못하면 ClassNotFoundException이 발생한다.
2. Linking
   * class가 load되고 나면, linking을 수행한다. 생성된 bytecode를 bytecode verifier가 적절한지 아닌지 확인해서 잘못되었으면 에러를 발생시킨다. 또한, 여기에서 class의 static 변수, 메소드에 메모리를 할당해준다.
3. Initialization
   * class loading의 마지막 단계로, 모든 static 변수에 원래 값이 할당되고, static block들이 실행된다.

#### 2.1.2 JVM Memory Areas
* Method area: metadate 같은 class 구조, constant runtime pool, method 코드 저장
* Heap: 어플리케이션 실행 동안 생성되는 모든 object 저장
* Stacks: 지역 변수, 중간 결과 값 저장. 이러한 모든 변수는 그 변수를 만드는 thread에 대한 지역 변수이다. 각각의 thread가 생성되는 순간에 JVM stack을 갖기 때문에 이러한 모든 지역 변수들은 thread-local 변수라고 한다.
* PC register: 지금 실행되고 있는 문장의 물리적 메모리 주소를 저장한다. Java에서는, 각 thread가 개별적인 PC register를 가진다.
* Java는 native code를 지원하고 사용하기도 한다. 많은 low level 언어는 C나 C++로 작성되어 있고, Native Method stack은 이러한 native code의 instruction을 가지고 있다.

### 2.2 JVM Execution Engine
JVM에 할당된 모든 코드는 execution engine에 의해 실행된다. execution engine이 byte code를 읽고 하나하나 실행한다. 이는 두 개의 내장 interpreter와 JIT compiler를 가지고 bytecode를 machine code로 변환해 실행한다. JVM에서, interpreter와 compiler 모두 native code를 만들어낸다. 이 둘의 다른 점은, native code를 생성하는 방법, 최적화 정도, 최적화에 드는 비용이다.

![Platform Specific Interpreters](https://user-images.githubusercontent.com/41356074/95745730-8dff9400-0cd0-11eb-9130-17e558055d8b.jpg)

#### 2.2.1 Interpreter
JVM interpreter는 미리 정의된 (JVM 명령어 to machine 명령어) mapping을 통해 각각의 bytecode 명령어를 알맞은 native 명령어로 변환한다. 이건 그냥 bytecode를 그대로 실행하는 것으로, 최적화를 수행하지 않는다.

#### 2.2.2 JIT Compiler
성능을 개선하기 위해, JIT compiler는 runtime에 JVM과 상호작용하고 적절한 bytecode를 native machine code로 컴파일한다. 일반적으로, JIT compiler는 (한 번에 한 줄을 가져가는 interpreter와는 다르게) 코드 블록을 가져가서 코드를 최적화하고 최적화된 machine code로 변환한다.

JIT compiler는 default로 사용 가능하다. 전체 Java 프로그램이 interpret 될 예정인 경우 JIT compiler가 동작하지 않게 할 수 있다. 그러나 JIT compiler가 동작하지 않도록 하는 것은 JIT 컴파일 문제가 발생했을 때 진단하는 경우를 제외하고는 추천할만한 방법이 아니다.

## 3) What is JRE?
JRE(Java Runtime Environment)는 library(jars), JVM과 Java로 작성된 어플리케이션을 실행하기 위한 다른 요소들을 묶은 software package이다. JVM은 JRE의 일부이다.

## 4) What is JDK?
JDK는 JRE의 상위 집합으로, JDK는 JRE가 가진 모든 것에 개발, 디버깅, 모니터링을 위한 tool까지 포함한 것이다. 즉, JDK는 Java 어플리케이션을 개발할 때 필요한 것이다.  


# 3. Data types in Java
## 1) Primitive Data Types
primitive data type은 메모리에 값을 직접 저장한다. Primitive data type은 object가 아니고 object에 대한 참조도 아니다. primitive에 저장된 값들을 literal이라고 하는데, literal은 고정된 값을 표현하는 소스 코드를 말한다. literal은 추가로 계산할 필요 없이 코드에 직접적으로 그 값이 나타난다.

## 2) Non-primitive Data Types
non-primitive/reference data type은 메모리에 object에 대한 참조를 저장한다. 변수에 저장된 참조를 이용해서 참조된 object의 field와 method에 접근할 수 있다. 
~~~java
String str = new String("Hi!!");
~~~
위의 코드가 실행되면, 먼저 메모리 블록이 할당되어 변수의 이름인 str이 해당 메모리 위치와 연관된다. 이 과정은 primitive data type 변수를 선언했을 때와 같다.

두 번째 부분에서 새로운 String object를 메모리에 생성하고 str 변수에는 String object의 참조 값(주소)을 저장한다.

### Multiple references can refer to same object
하나의 참조 변수에 저장된 object의 참조 값을 다른 참조 변수에도 할당할 수 있다. 이러한 경우, 두 참조 변수가 메모리 내의 같은 object를 참조하게 된다.
~~~java
// Declares String reference variable str1 and str2
String str1;
String str2;
  
// Assigns the reference of a String object "Hello" to str1
str1 = new String( "Hello World !!" );
  
// Assigns the reference stored in str1 to str2
str2 = str1;
 
System.out.println( str1 );         //Hello World !!
System.out.println( str2 );         //Hello World !!
~~~

# 4. Java Variables
## 1) Types of Variables in Java
### Instance variables

class 안에서 선언된 변수 중 static 키워드가 붙지 않은 것. non-static field는 instance variable이라고도 불리는데, 이는 그 값이 class의 각 instance마다 다르기 때문이다. 
~~~java
public class VariableExample
{
    int counter = 20;         //1 - Instance variable
}
~~~
### Static variables

class 안에서 선언된 변수 중 static 키워드가 붙은 것. class variable이라고도 한다. 이 변수에 대해서는 하나의 복사본만 존재한다는 것을 의미하기 때문에 이 class에 대한 instance가 아무리 많아도 다 같은 값을 가진다.
~~~java
public class VariableExample
{
    static float PI = 3.14f;    //2 - Class variable
}
~~~
### Local variables
메소드 내부에서 메소드가 실행되는 동안만 쓰이는 변수들이다. 지역 변수는 메소드 내부에서만 보이기 때문에 메소드 밖에서는 해당 변수에 접근할 수 없다.
~~~java
public class VariableExample
{
    public static void main( String[] args ) {
 
        int age = 30;     //3 - Local variable (inside method body)
    }
}
~~~
### Method arguments
메소드가 호출될 때 메소드에 전달되는 변수로, argument 또한 메소드 내부에서만 접근 가능하다. 위의 지역 변수와 다른 점은 메소드가 호출될 때 그 변수에 대한 값이 할당된다.
~~~java
public class VariableExample
{
    public static void main( String[] args ) {
 
        print( 40 );
    }
 
    public static void print ( int param ) {      //4 - Method Argument
 
        System.out.println ( param );
    }
}
~~~

## 2) Difference between Instance variables and Class Variables
* instance variable(non-static fields)는 class의 모든 instance가 다른 값을 가진다.
* class variable(static fields)는 하나의 값만 가지기 때문에 모든 instance가 같은 값을 가진다.
* instance variable에 접근하기 위해서는 반드시 class의 새로운 instance를 만들어야 한다.
* class variable은 class 참조를 통해 접근 가능하기 때문에 새로운 instance를 만들 필요가 없다.
~~~java
public class Data 
{
    int counter = 20;
 
    static float PI = 3.14f;
}

public class Main 
{
    public static void main(String[] args) 
    {
        Data dataInstance = new Data();
         
        //Need new instance
 
        System.out.println( dataInstance.counter );    //20
         
        //Can access using class reference
 
        System.out.println( Data.PI );                 //3.14 
    }
}
~~~

# 5. Java Wrapper Classes - Autoboxing and Unboxing Example
## 1) Java Wrapper Classes
Java에는 8개의 primitive data type이 있다. Java는 type wrapper를 제공하는데, 이는 primitive type을 object로 캡슐화하는 class이다. 
* wrapper class는 primitive data type을 감싸서 이를 object로 보이게 만든다. 
* wrapper class는 object를 다시 primitive data type으로 되돌리는 함수도 가진다.
* 각각의 primitive type은 그에 맞는 wrapper class를 가진다.

| primitive type | wrapper class |
|:----------------:|:---------------:|
|double|Double|
|float|Float|
|long|Long|
|int|Integer|
|short|Short|
|byte|Byte|
|char|Character|
|boolean|Boolean|

## 2) When to use Wrapper Classes
Java Wrapper class는 다음 시나리오에서 쓰인다
* 두 메소드가 하나의 primitive type의 같은 instance를 참조하고 싶을 때, 메소드의 인자로 wrapper class를 전달하면 됨
* Java Generic은 object만 취급하기 때문에 primitive type은 사용할 수 없다.
* Java Collection은 object만 취급
* data type에서 null을 참조하려는 경우, object 필요함. Primitive type에는 null을 값으로 넣을 수 없다.

## 3) Conversions
### 3.1 Converting Primitive type to Wrapper Class
다음 두 가지 방법이 있음
1. Using constructors
2. Using static factory methods
~~~java
// 1. using constructor
Integer object = new Integer(10);
 
// 2. using static factory method
Integer anotherObject = Integer.valueOf(10);
~~~

### 3.2 Converting Wrapper Class to Primitive Type
알맞은 instance 메소드를 사용하면 됨
~~~java
Integer object = new Integer(10);
 
int val = object.intValue();    //wrapper to primitive
~~~

## 4) Autoboxing and Unboxing
### 4.1 Autoboxing
Autoboxing은 primitive type을 그에 맞는 wrapper class로 자동적으로 바꾸는 것을 말한다. wrapper class type을 이용하는 인자나 참조에 primitive type을 바로 전달하거나 할당할 수 있다.
~~~java
Character ch = 'a';     //char to Character
 
List<Integer> integerList = new ArrayList<>();
 
for (int i = 1; i < 10; i++) 
{
    integerList.add(i);     //int to Integer
}
~~~
위의 코드에서 integerList는 int의 list가 아니라 Integer의 리스트인데, int 값을 바로 할당함. 이는 compiler가 자동적으로 Integer object를 만들기 때문이다. 따라서 runtime에서는 실제로 다음과 같이 동작한다.
~~~java
List<Integer> integerList = new ArrayList<>();
 
for (int i = 1; i < 10; i++) 
{
    integerList.add(Integer.valueOf(i));        //autoboxing
}
~~~

### 4.2 Unboxing
Unboxing은 wrapper class를 그에 맞는 primitive type으로 자동적으로 바꿔주는 것을 말함
~~~java
public static int sumOfEven(List<Integer> integerList) 
{
    int sum = 0;
    for (Integer i: integerList) {
        if (i % 2 == 0)
            sum += i;           //Integer to int
    }
    return sum;
}
~~~
위의 예시에서 '%' 연산자나 '+=' 연산자는 Integer object에 적용되지 않기 때문에 해당 부분을 runtime에서 intValue() 메소드를 통해 int로 바꿔준 후에 계산함


# 6. Java hashCode() and equals() – Contract, rules and best practices
hashCode()와 equals() 메소드는 java object의 부모 class인 Object class에 정의되어 있다. 따라서 모든 java object들은 이 메소드들의 기본 구현을 상속한다.

## 1) Usage of hashCode() and equals() Methods
* equals(Object otherObject): 두 object가 같은지 확인하기 위해 사용한다. 기본적으로는 두 object의 object 참조를 비교한다. 두 object가 같은 메모리 주소에 저장되어 있을 때에만 두 object를 같다고 한다.
* hashCode(): runtime에 object에 대한 고유한 정수 값을 반환한다. 기본적으로, (필수는 아니지만) heap에 있는 object의 메모리 주소 값을 통해 그 정수 값을 얻는다. 이 hashcode는 hashtable과 같은 자료구조에 object가 저장될 때 bucket 위치를 결정하는 데 사용된다.

### 1.1 Contract between hashCode() and equals()
일반적으로 equals() 메소드를 override할 때마다 hashcode() 메소드를 override 해야 한다. 이는 '동일한 객체는 동일한 hash code를 가져야 한다'는 hashcode() 메소드의 일반 계약을 유지하기 위함이다.

* Java 어플리케이션 실행 중 같은 object에 대해 두 번 이상 equals() 메소드를 호출한다면, equals() 메소드에서 사용하는 대상 object의 정보가 수정되지 않는 이상 hashcode() 메소드는 항상 같은 정수를 반환해야 한다. 이 정수는 어플리케이션의 실행마다 달라진다.
* 두 object가 equals() 메소드에 의해 같은 object로 판명되면, 두 object에 대해 hashcode() 메소드를 호출했을 때 같은 정수 값을 반환해야 한다.
* 두 object가 equals() 메소드에 의해 다른 object로 판명되었다고 해서 두 object에 대해 hashcode() 메소드를 호출했을 때 다른 정수 값을 반환해야 하는 것은 아니다. **그러나 unequal object에 대해 hashcode() 메소드가 다른 정수 값을 반환하는 것이 hash table의 성능을 개선하는 데는 도움이 된다.**  

## 2) Override the default behavior of hashCode() and equals()
### 2.1 Default Behavior
~~~java
public class Employee
{
    private Integer id;
    private String firstname;
    private String lastName;
    private String department;
 
    //Setters and Getters
}
~~~
위의 코드에서는 Employee class를 정의했다. 다음에서 두 employee object를 비교해보자.
~~~java
public class EqualsTest {
    public static void main(String[] args) {
        Employee e1 = new Employee();
        Employee e2 = new Employee();
 
        e1.setId(100);
        e2.setId(100);
 
        System.out.println(e1.equals(e2));  //false
    }
}
~~~
위의 코드에서는 'false' 값을 반환할 것이다. 그러나 id가 같은 두 employee object를 다르다고 판단하는 것이 옳을까? 실제로는 true 값을 반환하는 것이 낫다.

### 2.2 Should we override only equals() method?
다음은 위의 잘못된 동작을 수정하기 위해 equals() 메소드를 override한 코드이다.
~~~java
public boolean equals(Object o) {
    if(o == null)
    {
        return false;
    }
    if (o == this)
    {
        return true;
    }
    if (getClass() != o.getClass())
    {
        return false;
    }
     
    Employee e = (Employee) o;
    return (this.getId() == e.getId());
}
~~~
위의 method를 Employee class에 추가하면, 위의 EqualsTest가 'true'를 반환할 것이다. 이게 다일까? 다음 코드를 보자.
~~~java
import java.util.HashSet;
import java.util.Set;
 
public class EqualsTest
{
    public static void main(String[] args)
    {
        Employee e1 = new Employee();
        Employee e2 = new Employee();
 
        e1.setId(100);
        e2.setId(100);
 
        //Prints 'true'
        System.out.println(e1.equals(e2));
 
        Set<Employee> employees = new HashSet<Employee>();
        employees.add(e1);
        employees.add(e2);
         
        System.out.println(employees);  //Prints two objects
    }
}
~~~
위의 class는 두 번째 print문에서 두 object를 출력한다. 만약 두 employee object가 equal이라면, Set에도 오직 하나의 object만 저장되어야 한다. 그래서 HashSet 안에는 하나의 instance만 있어야 한다. 그런데 왜 이러한 결과를 보였을까?

### 2.3 Override hashCode() method also
java docs에서 말하듯, equals() 메소드를 override 했으면 반드시 hashCode() 메소드도 override 해야 한다. 따라서 Employee class에는 다음 메소드를 추가해야 한다.
~~~java
@Override
public int hashCode()
{
    final int PRIME = 31;
    int result = 1;
    result = PRIME * result + getId();
    return result;
}
~~~
이 메소드까지 Employee class에 추가하면, equalsTest에서도 하나의 instance만 출력할 것이다. 이를 통해 e1과 e2 사이의 동일함을 제대로 증명할 수 있다.

## 3) Java hashCode() and equals() best practices
1. hashCode()와 equals()를 만들 때는 항상 object의 같은 속성에 대해 만들어야 한다. 예컨대, 위의 예시에서는 employee id를 이용했다.
2. equals() 메소드는 반드시 consistent 해야 한다. 즉, object가 수정되지 않는 한 항상 같은 값을 반환해야 한다.
3. a.equals(b)가 true이면, a.hashCode() == b.hashCode()를 만족해야 한다.
4. 둘 중 하나를 override 했으면, 다른 하나도 override 해야 한다.


# 7. How to create immutable class in Java
immutable class는 한 번 생성된 후에는 그 state가 바뀌지 않는 class를 말한다. 

## 1) Rules to create immutable classes
1. class 내의 모든 변경 가능한 속성에 대해 setter 메소드를 제공하면 안 된다. 
2. 모든 field를 final, private하게 만든다. private으로 선언된 field는 class 밖에서 접근할 수 없고 final로 선언된 field는 실수로 그 값을 바꾸려고 할 때도 불가능하게 만들 수 있다.
3. subclass가 메소드를 override하지 못하게 한다. 이를 위해서는 class를 final로 선언하면 되는데, final class는 extend 될 수가 없다.
4. instance variable은 mutable일 수도, immutable일 수도 있다는 것을 항상 기억해야 한다. mutable object에 대해서는 내용을 복사해서 새로운 object에 넣고 이를 반환해야 한다. immutable variable은 추가 작업 없이도 바로 반환하면 된다.

## 2) Java immutable class example
~~~java
import java.util.Date;
 
/**
* Always remember that your instance variables will be either mutable or immutable.
* Identify them and return new objects with copied content for all mutable objects.
* Immutable variables can be returned safely without extra effort.
* */
public final class ImmutableClass
{
 
    /**
    * Integer class is immutable as it does not provide any setter to change its content
    * */
    private final Integer immutableField1;
 
    /**
    * String class is immutable as it also does not provide setter to change its content
    * */
    private final String immutableField2;
 
    /**
    * Date class is mutable as it provide setters to change various date/time parts
    * */
    private final Date mutableField;
 
    //Default private constructor will ensure no unplanned construction of class
    private ImmutableClass(Integer fld1, String fld2, Date date)
    {
        this.immutableField1 = fld1;
        this.immutableField2 = fld2;
        this.mutableField = new Date(date.getTime());
    }
 
    //Factory method to store object creation logic in single place
    public static ImmutableClass createNewInstance(Integer fld1, String fld2, Date date)
    {
        return new ImmutableClass(fld1, fld2, date);
    }
 
    //Provide no setter methods
 
    /**
    * Integer class is immutable so we can return the instance variable as it is
    * */
    public Integer getImmutableField1() {
        return immutableField1;
    }
 
    /**
    * String class is also immutable so we can return the instance variable as it is
    * */
    public String getImmutableField2() {
        return immutableField2;
    }
 
    /**
    * Date class is mutable so we need a little care here.
    * We should not return the reference of original instance variable.
    * Instead a new Date object, with content copied to it, should be returned.
    * */
    public Date getMutableField() {
        return new Date(mutableField.getTime());
    }
 
    @Override
    public String toString() {
        return immutableField1 +" - "+ immutableField2 +" - "+ mutableField;
    }
}
~~~
위의 class를 아래의 class에서 테스트해보자.
~~~java
class TestMain
{
    public static void main(String[] args)
    {
        ImmutableClass im = ImmutableClass.createNewInstance(100,"test", new Date());
        System.out.println(im);
        tryModification(im.getImmutableField1(),im.getImmutableField2(),im.getMutableField());
        System.out.println(im);
    }
 
    private static void tryModification(Integer immutableField1, String immutableField2, Date mutableField)
    {
        immutableField1 = 10000;
        immutableField2 = "test changed";
        mutableField.setDate(10);
    }
}
~~~
위의 테스트 결과는 다음과 같다.
~~~
100 - test - Tue Oct 30 21:34:08 IST 2012
100 - test - Tue Oct 30 21:34:08 IST 2012
~~~
위의 결과에서 볼 수 있듯이, reference를 이용해 instance variable을 바꿔도 그 값을 바꿀 수가 없기 때문에 class를 immutable이라고 할 수 있다.

## 3) Immutable classes in JDK
* String
* Wrapper classes(Integer, Long, Double etc)
* immutable collection classes(Collections.singletonMap() etc)
* Java enums
* java.util.Locale
* java.util.UUID
* java.lang.StackTraceElement

## 4) Benefits of making a class immutable
1. 만들고, 테스트하고, 사용하기 간단하다.
2. 자동적으로 thread-safe이고 synchronization 이슈가 발생하지 않는다. 
3. copy 생성자를 필요로 하지 않는다.
4. hashCode()가 lazy initialization을 사용할 수 있게 해주고, 반환 값을 cache할 수 있게 해준다.
5. 좋은 Map key, Set element를 만들어낸다. 이 object들은 collection에 있는 동안 state가 바뀌지 않기 때문


# 8. Difference between 32-bit java vs. 64-bit java
컴퓨터 구조에서, 64-bit computing은 datapath width, integer size, memory address width가 64bit인 프로세서를 사용한다는 것을 의미한다. 또한 64-bit CPU와 ALU 구조는 64bit 크기의 register, address bus, data bus를 기반으로 한다. 소프트웨어 관점에서, 64-bit computing은 64-bit의 가상 메모리 주소를 가지는 코드를 사용함을 의미한다. 
## 1) Understanding 32-bit architecture in detail
32-bit 운영체제에서는 RAM의 최대 용량은 4GB이다. 이는 단순히 32-bit 값으로는 더 많은 참조를 가질 수가 없기 때문이다.
~~~
2^32 = 4,294,967,296 i.e. roughly 4.29 GB
~~~

그래서 이론적으로 32-bit 시스템에서는 프로세스 하나 당 최대 4GB를 할당할 수 있다. 그러나 Windows에서 이를 불가능하게 하는 것은 process 주소 공간을 다루는 방법이다. Windows는 process 주소 공간을 반으로 나눈다. 첫 번째 반은 운영체제를 위한 것이고 나머지 반은 user process를 위한 것이다. 따라서 32-bit process는 2GB의 RAM만 사용할 수 있다. 더 안 좋은 것은, 주소 공간이 연속적이어야 한다는 것이고, 그래서 실제로는 Windows machine에서 사용할 수 있는 heap의 크기는 1.5-1.8GB인 게 대부분이다.

## 2) How 64-bit architecture is different?
32-bit 구조가 최대 4GB의 RAM을 사용할 수 있는 반면, 64-bit 구조는 이론적으로는 17.2 BILLION GB를 사용할 수 있다. 그러나 professional 또는 ultimate 버전에서 192GB 정도의 RAM을 사용할 수 있다. process 하나 당 사용할 수 있는 RAM 크기도 약 8TB의 가상 메모리에 접근할 수 있다.





