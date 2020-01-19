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
#### blocking 관련 문제가 극대화되는 Server-Client network program
Server
~~~java
ServerSocket server = new ServerSocket(10001);
System.out.println(“접속을 기다립니다.”);
while(true){
    Socket sock = server.accept();
     Service service = new Service (sock);
    service.start();
    serviceList.add(service);
}
~~~
Service
~~~java
class Service extends Thread {
    private Socket socket = null;
    private OuputStream out = null;
    private InputStream in = null;
    public Service(Socket socket)
    {
        this.socket = socket;
        out = socket.getOutputStraem();
        in = socket.getInputStream();
    }
    public run()
    {
        while(true) {
            String request = in.read();
            String response = processReq(request);
            out.write(response);
        }
    }
}
~~~
위와 같이 Server program을 작성하면 다음과 같은 특성
* client가 접속할 때마다 blocking됨
* client가 접속할 때마다 thread가 생성됨  

##### 기존 I/O의 Server는 blocking되므로 느림
client가 접속을 하면 새로운 thread를 생성하는데 이는 overhead가 발생하는 작업. 만약 한 client가 접속 후 짧은 시간 후에 다른 client가 접속을 시도하면 앞서 접혹한 thread가 모두 생성되기를 기다려야 함. 이렇게 기다려야 한다는 점에서 blocking I/O라고 하는 것  
뿐만 아니라 Service class 내부에서 socket request와 response를 사용할 때도 blocking 됨. socket에서 들어온 packet을 읽기 위해 read()를 호출하는 것은 I/O를 요청한 것이므로 해당 thread가 blocking됨

##### client가 접속할 때마다 thread가 생성됨
client가 접속할 때마다 thread가 생성되는데 접속 종료 후에는 thread가 사용 중지되므로 GC 대상이 됨. client가 빈번히 접속하고 끊는 네트워크 환경에서는 큰 overhead 발생  
물론 thread pool을 사용하면 thread가 GC 되는 것에 대한 overhead는 줄일 수 있지만 또다른 문제 발생. 그러나 만약 server에 많은 수의 client가 접속을 시도하게 되면 그만큼의 thread가 필요할 것이고 이는 서버의 자원 낭비를 일으킴  
위와 같은 이유로 기존의 java I/O는 C, C++과 같이 직접 System call을 이용해 입출력을 하는 언어보다 느림. C나 C++에서는 select()와 같은 System call을 사용하기 때문에 server 프로그램에서 client마다 thread를 만들 필요가 없음

# 2. NIO는 왜 기존 Java I/O 더 빠른가?
### 1) NIO는 Direct Buffer 로 커널 버퍼를 직접 핸들링하기 때문에 빠르다
기존 java I/O에서의 JVM 내부 메모리로의 복사 문제를 해결하기 위해 NIO에서는 kernel buffer에 직접 접근할 수 있는 class인 buffer class를 제공. 일종의 pointer buffer라고 볼 수 있는데 운영체제가 제공하는 효율적인 I/O handling service를 제공. 이를 통해 복사 문제로 발생한 CPU 자원의 비효율성, I/O 요청 thread가 blocking 되는 문제를 해결할 수 있음  

![buffer class](https://user-images.githubusercontent.com/41356074/72682436-5df3dd80-3b10-11ea-8a03-83d041a0fa05.png)  

위의 그림을 보면 buffer는 여러 자료형을 지원하지만 directbuffer는 bytebuffer만 지원하므로 kernel buffer를 직접 사용하고 싶으면 ByteBuffer만 사용해야 함
~~~java
ByteBuffer directBuf = ByteBuffer.allocateDirect(10);
~~~
위와 같이 사용해야 kernel buffer를 직접 이용할 수 있고 이를 통해 JVM 내부에 메모리가 할당됨
### 2) NIO에서 System Call을 간접적으로 사용가능하게 해주기 때문에 빠르다
위에서 봤던 Server Program의 예제를 보면, 많은 수의 thread가 생성되고 GC가 되어야 함. C나 C++로 만들어진 Server Program은 thread를 생성하지 않고도 많은 수의 client를 처리할 수 있는데, 이를 가능케 해주는 것이 OS 레벨에서 지원하는 Scatter/Gather 기술과 Select() System Call. Scatter/Gather은 System Call의 수를 줄이는 기술인데, 이를 통해 I/O를 빠르게 만들 수 있음. java NIO에서도 이런 것들을 가능하게 해주는 Class가 바로 Channel과 Selector

# 3. NIO의 Buffer class
앞서 말했지만, NIO에서 지원하는 많은 Buffer class 중 ByteBuffer class만 Direct buffer를 지원하기 때문에 kernel buffer에 직접 접근하는 NIO의 장점을 이용하기 위해서는 ByteBuffer의 allocateDirect()라는 method를 이용해야 함
### 1) ByteBuffer 생성
~~~java
ByteBuffer buf = ByteBuffer.allocateDirect(10); // 커널 버퍼를 직접 다루는 버퍼!
buf.clear();
~~~
### 2) ByteBuffer의 네 가지 pointer
* position : 현재 read/write 할 위치. ByteBuffer에서 get()으로 read를 시도할 경우, position 위치부터 읽기 시작하고 put()으로 write를 시도할 경우 position 위치부터 쓰기 시작함. position 위치는 read/write 작업에 따라 자동으로 위치가 조정됨
* limit : 현재 ByteBuffer의 유효한 read/write 위치. read/write가 가능한 범위를 나타냄
* capacity : ByteBuffer의 용량을 나타내므로 항상 ByteBuffer의 끝은 가리킴
* mark : 사용자가 특정 위치를 지정해두면, 되돌아가야할 때 사용 가능  
#### pointer 사이의 규칙
아래의 규칙을 어기면서 setter로 지정하면, Exception 발생
~~~
**0<=mark<=position<=limit<=capacity**
~~~

# 4. NIO의 Channel class
### 1) 개념
NIO의 Channel은 buffer에 있는 내용을 다른 어디론가 보내거나 다른 어딘가에 있는 내용을 buffer로 읽어들이기 위해 사용. 예를 들어, 네트워크 프로그래밍을 할 때, socket을 통해 들어온 내뇽을 ByteBuffer에 저장하거나 ByteBuffer로 packet 작성 후 socket을 통해 내보낼 때 Channel 사용. 이러한 channel을 ServerSocketChannel이나 Socket Channel이라고 함. 그런데 ServerSocketChannel이나 Socket Channel은 selector를 이용해 non-blocking 입출력을 할 수 있지만, FileChannel은 blocking만 가능한데 이는 OS나 시스템 중에서 file 입출력 시 non-blocking을 지원하지 않는 것이 있기 때문
### 2) FileChannel
FileChannel은 file에 있는 내용을 ByteBuffer로 불러오거나 ByteBuffer에 있는 내용을 file에 쓰는 역할. Channel은 직접 instance로 만들 수 없기 때문에 직접 생성자를 이용해 instance를 만드는 것이 아니라 OutputStream/InputStream에서 getChannel()을 이용해 만들어야 함
#### FileChannel 생성
~~~java
FileInputStream fis = new FileInputStream("test.txt");
FileChannel cin = fis.getChannel();

FileOutputStream fos = new FileOutputStream("test.txt");
FileChannel cout = fos.getChannel();

RandomAccessFile raf = new RandomAccessFile("test.txt", "rw");
FileChannel cio = raf.getChannel();
~~~
#### FileChannel에서 읽고 쓰는 방법
ByteBuffer에 있는 내용을 읽고 쓸 수 있음. read 함수를 호출하면, position~limit의 내용을 FileInputStream의 내용으로 채우고 write 함수를 호출하면, position~limit의 내용을 FileOutputStream에 채움
~~~java
FileInputStream fis = new FileInputStream("input.txt");
FileOutputStream fos = new FileOutputStream("output.txt");

ByteBuffer buf = ByteBuffer.allocateDirect(10);

FileChannel cin = fis.getChannel();
FileChannel cout = fos.getChannel();

cin.read(buf); // channel에서 읽어 buf에 저장!
buf.flip();
cout.write(buf); // buf의 내용을 channel에 저장!
~~~ 
![bytebuffer to file](https://user-images.githubusercontent.com/41356074/72683046-4409c900-3b17-11ea-9815-9dbaeb66a142.png)  

### 3) ByteBuffer와 Channel 을 이용한 File 읽고 쓰기
아래의 예시는 sample.txt에 있는 내용 중 10번째 byte부터 10개의 byte를 읽어 ByteBuffer에 저장한 후 그 10개의 byte를 file의 40번째 byte 위치부터 출력하는 프로그램
~~~java
RandomAccessFile raf = new RandomAccessFile("sample.txt", "rw");
FileChannel channel = raf.getChannel();

ByteBuffer buf = ByteBuffer.allocateDirect(10);
buf.clear();

raf.seek(10); // 파일의 10째 바이트로 파일포인터 이동
channel.read(buf); // channel에서 읽어 buf에 저장
buf.flip();

raf.seek(40);    // 파일의 40째 바이트로 파일포인터 이동
channel.write(buf); // buf의 내용을 channel에 저장

channel.close();
raf.close();
~~~
flip()은 ByteBuffer에 저장한 후 그 데이터를 읽기 위해서는 반드시 필요한 함수로, limit을 현재 position으로 설정하고 position을 0으로 설정하는 함수. flip()을 쓰지 않으면 position이 쓰기를 마친 지점을 그대로 가리키기 때문에 ByteBuffer에서 read를 수행하면 방금 write한 것이 읽히는 것이 아니라 쓰기를 마친 지점의 다음 index부터 읽힘