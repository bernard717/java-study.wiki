# 1. Java IO가 다른 언어보다 느린 이유
### 1) Java IO 예시
아래와 같이 file에 문자 기반 I/O를 사용하기 위해서는 fileWriter나 fileReader를 만들고 추가 기능을 위해 PrintWriter등의 class, buffer 기능을 추가해 속도 향상을 하기 위한 BufferedReader/BufferedWriter를 사용함  
![java io structure](https://media.oss.navercorp.com/user/16758/files/85537a80-3957-11ea-9bf1-3cf517e7389b)

### 2) Java IO가 느린 이유
기존 Java IO는 kernel buffer를 직접 핸들링할 수 없어 느림. 기존의 Java IO가 disk에서 file을 읽어오는 과정은 다음과 같음  
![java io reading disk](https://media.oss.navercorp.com/user/16758/files/525db680-3958-11ea-9f0b-cb876234ee69)
1. process(JVM)가 file을 읽기 위해 kernel에 명령 전달
2. kernel은 system call(read())를 호출
3. disk controller가 물리적 disk로부터 file을 읽어옴
4. DMA를 이용해 kernel buffer로 복사
5. process(JVM) 내부 buffer로 복사  

따라서 다음과 같은 문제 발생
#### JVM 내부 buffer로 복사할 때 CPU의 관여
물리적 disk에서 kernel 영역으로 복사하는 것은 DMA가 하기 때문에 CPU가 관여하지 않으므로 overhead 적음. 만약 직접 kernel buffer를 사용할 수 있다면 CPU 자원이 낭비되지 않겠지만 java에서는 CPU를 사용해서 내부 buffer로까지 복사를 해야 사용 가능  
#### 복사 buffer 활용 후 GC 대상이 됨
Java I/O에서 내부 buffer로 사용한 data 변수(기본적으로는 배열)는 GC의 대상. buffer로 사용하고 난 후에는 필요 없기 때문이고 java에서 GC는 overhead
#### 복사가 진행되는 동안 IO를 요청한 thread blocking
위의 그림에서 kernel buffer로부터 JVM 내부 buffer로 복사하는 동안 thread가 blocking 됨. 만약 kernel buffer에 직접 접근할 수 있다면 그 시간동안 thread는 blocked 되지 않을 수 있음
