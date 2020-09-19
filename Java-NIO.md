# 1. Java IO가 다른 언어보다 느린 이유
### 1) Java IO 예시
file에 문자 기반 I/O를 사용하기 위해서는 fileWriter나 fileReader를 만들고 추가 기능을 위해 PrintWriter등의 class, buffer 기능을 추가해 속도 향상을 하기 위한 BufferedReader/BufferedWriter를 사용함  

### 2) Java IO가 느린 이유
기존 Java IO는 kernel buffer를 직접 핸들링할 수 없어 느림. 기존의 Java IO가 disk에서 file을 읽어오는 과정은 다음과 같음  
![Buffer handing and kernel vs user space](https://user-images.githubusercontent.com/41356074/93659193-b7d0ec80-fa7d-11ea-8d72-9d1055faca1b.jpg)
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

![java nio buffer](https://media.oss.navercorp.com/user/16758/files/91b02100-3b6b-11ea-9fc0-412990183e59)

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
ByteBuffer buf = ByteBuffer.allocateDirect(10); // 커널 버퍼를 직접 다루는 버퍼
buf.clear();
~~~
### 2) Basic Buffer Usage
Buffer를 이용해 data를 read/write하는 것을 다음과 같은 4가지 단계를 거침
1. Write data into the Buffer
2. Call buffer.flip()
3. Read data out of the Buffer
4. Call buffer.clear() or buffer.compact()  

buffer에 data를 쓸 때, buffer는 얼마나 많은 data를 썼는지 추적. data를 읽어야 할 때, flip()을 이용해 buffer를 writing mode에서 reading mode로 바꿔야 함. reading mode에서는 buffer에 쓰인 모든 data를 읽을 수 있음  
다 읽고 나면, buffer가 쓸 준비가 되도록 clear를 해줘야 하는데 이를 위해서는 clear() 또는 compact() 호출. clear()는 전체 buffer를 clear하는 반면, compact()는 읽은 data에 대해서만 clear하기 때문에 읽지 않은 data는 buffer의 시작지점으로 옮겨지고 새로운 data는 그 다음부터 쓰여짐

### 3) ByteBuffer의 네 가지 pointer
buffer는 근본적으로 memory block이기 때문에 여기에 data를 쓸 수 있고 나중에 이를 다시 읽을 수 있음. 이 memory block은 NIO Buffer 객체로 싸여있는데 이 객체가 여러 method를 지원함으로써 memory block을 다루기가 더 쉬워짐  
![buffer capacity, position and limit](https://user-images.githubusercontent.com/41356074/93659272-66752d00-fa7e-11ea-88d3-1e7eb1d93287.jpg)

* position : 현재 read/write 할 위치. ByteBuffer에서 get()으로 read를 시도할 경우, position 위치부터 읽기 시작하고 put()으로 write를 시도할 경우 position 위치부터 쓰기 시작함. position 위치는 read/write 작업에 따라 자동으로 위치가 조정됨
* limit : read/write가 가능한 범위를 나타냄. write mode에서는 limit이 capacity와 같음. write mode에서 read mode로 바뀔 때, write mode의 position을 read mode의 limit이 가리키게 됨. 즉, 쓴 지점까지 읽을 수 있음을 의미
* capacity : ByteBuffer의 용량을 나타내므로 항상 ByteBuffer의 끝을 가리킴
* mark : 사용자가 특정 위치를 지정해두면, 되돌아가야할 때 사용 가능  
#### pointer 사이의 규칙
아래의 규칙을 어기면서 setter로 지정하면, Exception 발생
~~~
**0<=mark<=position<=limit<=capacity**
~~~
### 4) Buffer methods
#### Writing data to a buffer
Buffer에 data를 쓰는 방법은 다음 두 가지
1. Write data from a Channel into a Buffer
~~~java
int bytesRead = inChannel.read(buf); //read into buffer
~~~
2. Write data into the Buffer yourself, via the buffer's put() methods.
~~~java
buf.put(127);   
~~~  

#### flip()
Buffer를 writing mode에서 reading mode로 바꿈. position을 0으로 설정하고, limit을 원래 position 위치로 설정

#### reading data from a buffer
Buffer에서 data를 읽는 방법은 다음 두 가지
1. Read data from the buffer into a channel
~~~java
int bytesWritten = inChannel.write(buf);  //read from buffer into channel
~~~
2. Read data from the buffer yourself, using one of the get() methods
~~~java
byte aByte = buf.get();    
~~~  

#### rewind()
position은 0으로 설정하고 limit은 그대로 둠으로써 data를 다시 읽을 수 있도록 함

#### clear() and compact()
data 읽기를 마치고 Buffer로 하여금 쓰기를 하도록 준비시킬 때, clear() 또는 compact() 호출
* clear() : position을 0으로 설정하고 limit은 capacity로 설정. Buffer 내에 있는 data 자체가 사라지는 것이 아니라 buffer 내의 data가 읽힌 data인지 아닌지도 모르게 만드는 것
* compact() : 아직 읽어야 하는 data가 남아있는데 일단은 쓰기 작업을 먼저 해야 하는 경우, compact() 호출. compact()는 아직 안 읽은 data를 buffer의 첫 부분에 복사하고 position은 바로 그 다음 index로 설정함으로써 덮어쓰지 못하도록 함

#### mark() and reset()
mark()를 통해 특정 위치를 정한 후, 나중에 reset()을 호출하면, 해당 위치로 position을 설정할 수 있음
~~~java
buffer.mark();

//call buffer.get() a couple of times, e.g. during parsing

buffer.reset();  //set position back to mark
~~~

#### equals() and compareTo()
* equals()
two buffers are equal if:
1. same type (e.g. char, byte, etc)
2. 남은 data 양이 같음
3. 그 남은 data가 모두 같음  

즉, equals는 모든 element를 하나하나 비교하는 것이 아니라 남은 element들만 비교하는 것  

* compareTo()
두 buffer의 정렬 등의 작업을 위해 남은 element들을 비교. a buffer is considered "smaller" than another buffer if:
1. The first element which is equal to the corresponding element in the other buffer, is smaller than that in the other buffer.
2. All elements are equal, but the first buffer runs out of elements before the second buffer does (it has fewer elements)  

#### duplicate()
buffer의 복사본을 생성할 때 사용하는 method. 데이터와 기본 속성들을 모두 복사한 새로운 buffer를 생성하는 것은 아니고 단지 원본 buffer와 같은 메모리 공간을 참조하는 buffer를 생성하는 것. 즉, 각자의 기본 속성(position, limit 등)을 갖지만 buffer에 저장된 데이터는 같은 메모리 공간을 참조하고 있기 때문에 어느 한 쪽에서 data를 수정하면 원본과 복사본 buffer 모두에 반영됨

#### slice()
duplicate()로 생성된 buffer가 원본과 동일한 크기를 갖는 복사본을 생성하는 것인데 반해, slice()는 buffer의 일부분만을 복사하는 method. 원본 buffer의 position에서 limit까지만을 떼어내어 생성. duplicate()과 달리 각각의 기본 속성이 초기화됨. 같은 메모리 공간을 참조하기 때문에 어느 한 쪽에서 data를 수정하면 원본과 복사본 buffer 모두에 반영됨
~~~java
private ByteBuffer getBuffer(ArrayList queue, boolean wait){
	synchronized(queue) {
		if(queue.isEmpty()) {
			if(wait) {
				try {
					queue.wait();
				} catch (InterruptedException e) {
					return null;
				}
			} else {
				return null
			}
		}
		return (ByteBuffer) queue.remove(0);
	}
}

private void putBuffer(ByteBuffer buffer, ArrayList queue) {
	buffer.clear();
	synchronized(queue) {
		queue.add(buffer);
		queue.notify();
	}
}
~~~


# 4. NIO의 Channel class
### 1) 개념
NIO의 Channel은 buffer에 있는 내용을 다른 어디론가 보내거나 다른 어딘가에 있는 내용을 buffer로 읽어들이기 위해 사용. 예를 들어, 네트워크 프로그래밍을 할 때, socket을 통해 들어온 내뇽을 ByteBuffer에 저장하거나 ByteBuffer로 packet 작성 후 socket을 통해 내보낼 때 Channel 사용. 이러한 channel을 ServerSocketChannel이나 Socket Channel이라고 함. 그런데 ServerSocketChannel이나 Socket Channel은 selector를 이용해 non-blocking 입출력을 할 수 있지만, FileChannel은 blocking만 가능한데 이는 OS나 시스템 중에서 file 입출력 시 non-blocking을 지원하지 않는 것이 있기 때문
### 2) Channel vs Stream
channel이 data를 전달하는 것은 Stream과 상당히 유사하지만 channel은 stream의 확장이나 발전된 형태는 아님. channel은 일종의 gateway에 해당하는데, 기존의 file이나 socket 등에서 활용하던 stream이 native IO 서비스를 이용할 수 있도록 도와주는 method를 제공
* channel은 data를 보내거나 받기 위한 target으로 ByteBuffer를 사용함. channel의 한쪽에서 ByteBuffer를 channel로 보내면 channel은 ByteBuffer에 저장된 data(byte)를 반대편으로 흘려 보냄. 반대편에서는 channel을 통해 전송된 data를 ByteBuffer로 읽어들이는 것. 운영체제의 기본적인 data 형식이 byte이고 java에서 사용하는 기본 data 형식인 'byte'와 시스템에서 사용하는 'Byte'는 그 저장 위치 및 형태가 다르기 때문에 간접적으로 ByteBuffer를 사용함으로써 여러 가지 native 서비스를 이용하도록 하기 위함임.
* channel을 통해 data를 주고 받으면, 운영체제 수준의 native IO 서비스들을 직간접적으로 이용할 수 있음. 따라서 기본적으로 channel을 통한 IO 통신은 기존의 stream보다 좀더 효율적이고 기존에는 지원되지 않던 memory map file, file locking 같은 기능도 이용할 수 있게 됨. 이러한 기능들을 이용할 수 있게 된 중요한 배경 중의 하나는 ByteBuffer가 kernel 영역의 메모리 공간을 사용하기 때문
* channel은 stream과 달리 단방향 뿐만 아니라 양방향 통신도 가능
### 3) FileChannel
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
ByteBuffer에 있는 내용을 읽고 쓸 수 있음. read 함수를 호출하면, position-limit의 내용을 FileInputStream의 내용으로 채우고 write 함수를 호출하면, position-limit의 내용을 FileOutputStream에 채움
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

#### filechannel 객체는 thread에 안전함
같은 filechannel instance에 대해 여러 thread들이 동시에 method를 호출해도 동기화 문제가 발생하지 않음. 이는 같은 process, 즉 같은 JVM 내에서만 해당되는 것. filechannel에서 여러 thread가 접근할 때 주의해야 하는 부분은 file size와 channel의 position. 따라서 filechannel은 여러 thread가 접근했을 때, 만약 어떤 한 thread가 file size 또는 filechannel의 position을 변경하는 부분을 수행하는 method를 호출하면 다른 thread들은 그 thread가 해당 작업을 마무리할 때까지 기다렸다가 수행하도록 되어 있음. 따라서 여러 thread들의 동시 접근에 대해 순차적이고 안전한 동작이 가능하도록 보장됨

#### filechannel은 항상 blocking mode이며 non-blocking mode로 설정할 수 없음
현대의 운영체제들은 세련되고 강력한 caching과 prefetch 알고리즘으로 disk의 IO를 빠르게 처리함. 그런데 non-blocking mode를 이용할 경우, 근본적인 처리 루틴이 달라 이런 운영체제의 효율적인 기능을 이용하는 데 제한을 받게 됨. 따라서 filechannel은 blocking mode를 사용하는 것. 그래서 최선의 방법은 asynchronous file IO. 비동기식 IO에서는 process가 운영체제에게 하나 또는 그 이상의 IO 요청을 함. 그 후 프로세스는 blocking mode와 다르게 그 결과를 기다리지 않고 다른 일을 하고 운영체제는 해당 IO가 완료되면 프로세스에게 그 IO 요청에 대한 처리 결과를 알려주는 방식

#### file locking
중요한 점
* file locking은 channel이 아닌 file을 대상으로 하는 것
* file locking은 동일한 JVM 내부의 여러 thread가 아닌, 외부 process 사이에서 file의 접근을 제어하기 위한 것

### 4) ByteBuffer와 Channel 을 이용한 File 읽고 쓰기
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

### 5) Channel Implementations
* FileChannel : read data from files / write data to files
* DatagramChannel : read and write data over the network via UDP
* SocketChannel : read and write data over the network via TCP
* ServerSocketChannel : 들어오는 TCP connection을 받아들이도록 허용. 각각의 connection에 대해 SocketChannel 생성

# 5. NIO Scatter / Gather
### 1) 개념
scatter/gather는 channel로부터 읽고, channel에 쓰는 데 사용되는 개념으로, 따로 전송된 data들을 묶어서 작업해야 할 때 효과적으로 사용 가능. 예를 들어, header, body로 구성된 message를 서로 다른 buffer에 저장하는 데 사용할 수 있음
### 2) Scattering Reads
하나의 channel로부터 읽은 data를 여러 buffer에 저장하는 것  
![Scattering read](https://user-images.githubusercontent.com/41356074/93659297-acca8c00-fa7e-11ea-8d4c-79c8a99124cf.jpg)

아래의 예시를 보면, buffer array가 channel.read()의 인자로 들어가는데, header에 data가 꽉 차면, 다음 body에 남은 data가 들어가는 구조. 즉, header의 길이가 128byte로 고정되어 있는 경우에만 적용 가능
~~~java
ByteBuffer header = ByteBuffer.allocate(128);
ByteBuffer body   = ByteBuffer.allocate(1024);

ByteBuffer[] bufferArray = { header, body };

channel.read(bufferArray);
~~~
### 3) Gathering Writes
여러 buffer에서 모은 data를 channel에 쓰는 것  

![Gathering write](https://user-images.githubusercontent.com/41356074/93659302-b0f6a980-fa7e-11ea-80c2-77855cb69087.jpg)

아래의 예시에서는 buffer의 내용을 channel에 쓰는 작업을 하는데, buffer의 position과 limit 사이에 있는 data만 쓰기 작업의 대상이므로 gathering write는 scattering read와 다르게 동적으로 변하는 크기를 반영할 수 있음 
~~~java
ByteBuffer header = ByteBuffer.allocate(128);
ByteBuffer body   = ByteBuffer.allocate(1024);

//write data into buffers

ByteBuffer[] bufferArray = { header, body };

channel.write(bufferArray);
~~~

# 6. NIO Selector
### 1) 왜 selector를 사용하는가?
하나의 thread를 통해 여러 개의 channel을 다룰 수 있도록 하는 것이 selector의 장점. OS에서 thread 사이에 switching 하는 것은 overhead가 발생하는 작업일 뿐만 아니라, 각각의 thread가 일정 자원을 소비하기 때문에 thread를 적게 생성할수록 좋음  
그러나 여러 개의 core를 가진 CPU에서 multitasking 하지 않는 것도 자원의 낭비일 수 있기 때문에 thread 수를 적절히 조절하는 것이 중요함  
![java nio - a thread uses a selector to handle 3 channels](https://user-images.githubusercontent.com/41356074/93659512-d684b280-fa80-11ea-9303-8a5c25eb0be4.jpg)

### 2) 생성 및 등록
#### Selector 생성
~~~java
Selector selector = Selector.open();
~~~
#### Registering Channels with the Selector
channel을 selector와 사용하기 위해서는 등록 과정이 필요함. 그런데, Channel은 Selector와 사용하기 위해서는 non-blocking mode가 되어야 함. 따라서 non-blocking mode를 지원하지 않는 FileChannel은 Selector를 사용할 수 없고 그 외의 SocketChannel 등은 사용 가능  
아래의 예시를 보면 register() method에 두 번째 매개변수가 있는 것을 확인 가능. 이것은 'interest set'을 가리키는데, selector를 통해 Channel에서 받아들일 것 중에 어떤 event에 관심이 있는 지를 나타내는 것. event의 종류에는 다음 네 가지가 있음
1. Connect : 다른 server에 성공적으로 연결된 경우 "connect ready"
2. Accept : incoming connection을 받아들이는 경우 "accept ready"
3. Read : 읽을 수 있는 data를 가진 경우 "read ready"
4. Write : channel에 data를 쓰는 것이 가능한 경우 "write ready"  

이러한 네 가지 사건을 다음과 같은 상수로 나타냄
1. SelectionKey.OP_CONNECT
2. SelectionKey.OP_ACCEPT
3. SelectionKey.OP_READ
4. SelectionKey.OP_WRITE  

~~~java
channel.configureBlocking(false);

SelectionKey key = channel.register(selector, SelectionKey.OP_READ);
~~~

### 3) SelectionKey
앞서 살펴봤듯이, register()를 이용해 Channel을 Selector에 등록하면, SelectionKey 객체를 반환하는데 이 SelectionKey 객체는 다음과 같은 속성을 가짐
1.  The interest set
2. The ready set
3. The Channel
4. The Selector
5. An attached object (optional)  

#### Interest Set
"selecting"에서 관심이 있는 사건의 집합으로 다음과 같이 확인 가능
~~~java
int interestSet = selectionKey.interestOps();

boolean isInterestedInAccept  = interestSet & SelectionKey.OP_ACCEPT;
boolean isInterestedInConnect = interestSet & SelectionKey.OP_CONNECT;
boolean isInterestedInRead    = interestSet & SelectionKey.OP_READ;
boolean isInterestedInWrite   = interestSet & SelectionKey.OP_WRITE;
~~~

#### Ready set
channel이 준비된 작업들의 집합을 나타냄. selection 이후에 ready set에 접근하게 됨
~~~java
int readySet = selectionKey.readyOps();

selectionKey.isAcceptable();
selectionKey.isConnectable();
selectionKey.isReadable();
selectionKey.isWritable();
~~~

#### Channel + Selector
Selectionkey를 통해 channel, selector에 접근하는 방법은 다음과 같음
~~~java
Channel  channel  = selectionKey.channel();

Selector selector = selectionKey.selector();    
~~~

### 4) Selecting Channels via a Selector
Selector에 하나 이상의 channel을 등록했다면, select() method를 이용해 관심있는 event에 대해 "ready" 상태인 channel을 반환. 예를 들어, read-ready인 channel에 관심이 있다면, select()를 통해 해당 channel을 받을 수 있음. 다음은 select() method 종류
* int select() : 등록한 사건에 대해 ready 상태인 channel이 나타날 때까지 block
* int select(long timeout) : select()와 같은 동작을 하지만 정해진 timeout이 끝날 때까지만 block
* int selectNow() : ready 상태인 channel 아무거나 반환하기 때문에 block도 하지 않음  

해당 method를 통해 반환된 int값은 마지막으로 select()를 호출한 시점부터 ready 상태가 된 channel 개수를 나타냄

#### selectedKeys()
select()를 통해 ready 상태인 channel이 하나 이상임을 알았을 때, selectedKeys() method를 호출함으로써 ready channel에 접근 가능
~~~java
Set<SelectionKey> selectedKeys = selector.selectedKeys();
~~~
SelectionKey는 해당 selector에 대한 channel 등록을 나타내는 key
~~~java
Set<SelectionKey> selectedKeys = selector.selectedKeys();

Iterator<SelectionKey> keyIterator = selectedKeys.iterator();

while(keyIterator.hasNext()) {
    
    SelectionKey key = keyIterator.next();

    if(key.isAcceptable()) {
        // a connection was accepted by a ServerSocketChannel.

    } else if (key.isConnectable()) {
        // a connection was established with a remote server.

    } else if (key.isReadable()) {
        // a channel is ready for reading

    } else if (key.isWritable()) {
        // a channel is ready for writing
    }

    keyIterator.remove();
}
~~~
위의 예시에서 selected key set 내의 각 key에 대해, key에 의해 참조된 channel이 어떤 것에 대해 ready 상태인지를 결정  
각 iteration에서 마지막에 keyIterator.remove()를 호출하는데, 이는 selector가 스스로 selected key set에서 selectionkey instance를 제거하지 않기 때문. channel을 처리하는 것이 끝나면, 이 remove 작업을 해줘야 하고 channel이 다시 "ready" 상태가 되면 selected key set에 다시 추가됨

### 5) wakeup() and close()
#### wakeup()
select()를 호출했는데 block된 thread는 channel이 준비되지 않았어도 select()를 떠나도록 할 수 있음. 이를 위해서는 해당 Selector에 대해 다른 thread가 Selector.wakeup()를 호출해야 함
#### close()
Selector 사용이 끝나면 close() 호출. 이를 통해 Selector를 닫고, Selector에 등록된 SelectionKey를 무력화함. channel들이 닫히는 것은 아님

### 6) full selector example
~~~java
Selector selector = Selector.open();

channel.configureBlocking(false);

SelectionKey key = channel.register(selector, SelectionKey.OP_READ);


while(true) {

  int readyChannels = selector.selectNow();

  if(readyChannels == 0) continue;


  Set<SelectionKey> selectedKeys = selector.selectedKeys();

  Iterator<SelectionKey> keyIterator = selectedKeys.iterator();

  while(keyIterator.hasNext()) {

    SelectionKey key = keyIterator.next();

    if(key.isAcceptable()) {
        // a connection was accepted by a ServerSocketChannel.

    } else if (key.isConnectable()) {
        // a connection was established with a remote server.

    } else if (key.isReadable()) {
        // a channel is ready for reading

    } else if (key.isWritable()) {
        // a channel is ready for writing
    }

    keyIterator.remove();
  }
}
~~~

# 7. java NIO vs IO
### 1) Stream Oriented vs Buffer Oriented
#### stream oriented
java IO가 stream oriented라는 것은, stream으로부터 한 번에 하나 이상의 byte를 읽는다는 것으로, 이 byte들은 cache로 저장되지 않음. stream 내에서 앞뒤로 움직이는 것은 불가능 
#### buffer oriented
읽은 data를 buffer에 저장하기 때문에 필요하면 buffer 내에서 앞뒤로 움직일 수 있고 이는 작업 시 유연성을 부여. 하지만 buffer에 원하는 data가 모두 있는지 확인할 필요가 있고 아직 작업하지 않은 data 위에 다른 data를 덮어쓰는 것도 피해야 함

### 2) How NIO and IO Influences Application Design
NIO와 IO 사이에서 하나를 선태가는 것은 application design에서 다음과 같은 측면에 영향을 줄 것
1. The API calls to the NIO or IO classes
2. The processing of data
3. The number of thread used to process the data  

#### The API calls
NIO를 사용할 때와 IO를 사용할 때의 API call이 다른 것은 당연. InputStream 등을 통해 byte를 읽는 대신, 읽은 data는 buffer에 저장된 후에 처리될 수 있음

#### The processing of data
예를 들어 다음과 같은 textual data를 기반으로 한 stream을 처리한다고 하자
~~~
Name: Anna
Age: 25
Email: anna@mailserver.com
Phone: 1234567890
~~~
위와 같은 data를 처리하기 위해 IO design에서는 아래와 같은 프로그램 이용
~~~java
InputStream input = ... ; // get the InputStream from the client socket

BufferedReader reader = new BufferedReader(new InputStreamReader(input));

String nameLine   = reader.readLine();
String ageLine    = reader.readLine();
String emailLine  = reader.readLine();
String phoneLine  = reader.readLine();
~~~
각 줄을 읽을 때마다 변수에 문자열이 할당됨. 즉, 읽어야 할 새로운 data가 있을 때만 프로그램이 진행되고 각 단계마다 data가 무엇인지 알게 됨. data의 특정 부분을 읽는 방식으로 thread가 진행되고 나면, 다시 돌아와서 읽지는 않음  
![java io - reading data from a blocking stream](https://user-images.githubusercontent.com/41356074/93659392-a4268580-fa7f-11ea-9d7a-8e47f2d89350.jpg)

다음은 NIO design에서 같은 data를 처리하기 위해 사용하는 프로그램
~~~java
ByteBuffer buffer = ByteBuffer.allocate(48);

int bytesRead = inChannel.read(buffer);
~~~
두 번째 줄을 보면, channel에서 읽은 data를 ByteBuffer에 넣는데, 원하는 data 전부가 buffer에 저장되었는지는 알 수 없음. 알 수 있는 것은 buffer에 몇 byte 정도 존재하기는 한다는 것뿐이므로 작업을 하기에는 더 어려움. 원하는 data가 제대로 들어왔는지 확인할 수 있는 방법이 따로 없기 때문에 하나하나 확인해봐야 함
~~~java
ByteBuffer buffer = ByteBuffer.allocate(48);

int bytesRead = inChannel.read(buffer);

while(! bufferFull(bytesRead) ) {
    bytesRead = inChannel.read(buffer);
}
~~~
위의 예시는 data를 사용하기 전에 제대로 들어왔는지 확인하는 프로그램으로, bufferFull()은 buffer에 읽은 data가 얼마나 들어 왔는지 추적하는 method  
![java nio - reading data from a channel until all needed data is in buffer](https://user-images.githubusercontent.com/41356074/93659396-a852a300-fa7f-11ea-96f6-243dd4924c9f.jpg)

### 3) 요약
#### NIO
NIO는 하나 혹은 적은 수의 thread를 이용해 여러 개의 channel(network connections or files)를 관리할 수 있도록 하지만, blocking stream에서 data를 읽는 것보다 data를 parsing하는 작업이 더 복잡할 수도 있음  
그래서 chat server처럼 수많은 connection을 동시에 관리해야 하는데 각 connection에서 보내는 data가 적은 경우에는 NIO server를 사용하는 것이 좋음  
![java nio - a single thread managing multiple connections](https://user-images.githubusercontent.com/41356074/93659399-aee11a80-fa7f-11ea-85ed-1d6534149cd9.jpg)

#### IO
반면 적은 수의 connection에 대해 한 번에 많은 양의 data를 주고 받는다면, classic IO server가 효과적  
![java io - a classic IO server design - one connection handled by one thread](https://user-images.githubusercontent.com/41356074/93659401-b43e6500-fa7f-11ea-8f3f-68a9ba05b84b.jpg)

# 8. How Java I/O Works Internally at Lower Level?
### 1) Buffer Handling and Kernel vs User Space
"input/output"은 buffer에서 data를 넣고 빼는 것, 그 이상도 이하도 아님. 아래의 그림은 block data가 하드디스크와 같은 외부 자원으로부터 실행 중인 process의 memory 영역(e.g. RAM)에 어떻게 들어가는 지에 대한 논리적 도식이고 각 단계는 다음과 같음
1. process가 read() system call을 호출함으로써 buffer가 채워져야 함을 요청
2. kernel이 disk controller에게 disk로부터 data를 가져오도록 명령 전달
3. disk controller는 DMA에 의해 CPU 도움 없이, data를 kernel memory buffer에 write
4. disk controller가 buffer 채우는 작업을 마치면, kernel이 kernel 영역 내의 임시 buffer에 있던 data를 process에 의해 특정된 buffer에 복사 (단, process에 의해 요청된 data가 이미 kernel 영역에 있다면, 곧바로 복사해 줄 수 있고, 없으면 kernel이 data를 가져오는 동안 process는 정지)  
![Buffer handing and kernel vs user space](https://user-images.githubusercontent.com/41356074/93659449-1c8d4680-fa80-11ea-884e-9579b01ebca7.jpg)

### 2) Virtual Memory
virtual memory는 다음과 같은 두 가지 이점을 가짐
1. 하나 이상의 가상 주소가 같은 물리적 메모리를 참조 가능
2. 가상 메모리 공간이 실제 하드웨어 메모리 공간보다 클 수 있음  

앞의 section을 보면, '왜 disk controller로 하여금 data를 user space의 buffer로 곧바로 보내는 대신, kernel space에서 user buffer로 data를 복사할까?'라는 의문이 생김. 이는 virtual memory와 그로 인한 위의 장점 1번 때문  

![virtual memory](https://user-images.githubusercontent.com/41356074/93659462-40508c80-fa80-11ea-9d8b-86a23dbc1f83.jpg)

kernel space의 주소를 user space의 가상 주소와 같은 물리적 주소에 mapping함으로써, 물리적 메모리 주소에만 접근할 수 있는 DMA hardware가 buffer에 채운 것이 kernel과 user space process 모두에게 visible  
이를 통해 kernel과 user space 사이의 복사본을 만들 필요가 없지만, kernel과 user buffer가 같은 page 정렬을 공유해야 함. buffer는 disk controller가 사용하는 block size의 배수가 되어야 함

### 3) Memory Paging
virtual memory의 두 번째 이점을 위해, virtual memory paging이 필요함




# 9. NIO: Non-blocking Server
### 1) Non-blocking IO Pipelines
non-blocking IO pipeline은 non-blocking IO를 처리하는 component의 chain  

![java nio - a thread uses a selector to handle 3 channels](https://user-images.githubusercontent.com/41356074/93659512-d684b280-fa80-11ea-9303-8a5c25eb0be4.jpg)

- component는 Selector를 이용해서 Channel이 읽기 대상인 data를 언제 갖는지 확인. 그러면, component가 input data를 읽고 이에 따라 output을 만들어냄. 그 output은 다시 channel에 쓰임 
- non-blocking IO pipeline은 꼭 data에 대해 읽기/쓰기 작업을 모두 해야하는 것은 아님. data를 읽기만 할 수도, 쓰기만 할 수도 있음
- 위의 도식은 하나의 component만 보여주지만, 들어오는 data를 처리하는 하나 이상의 component를 가질 수 있음
- 여러 channel로부터 동시에 읽기도 가능 (e.g. reading data from multiple SocketChannels)
### 2) Non-blocking vs Blocking IO Pipelines
non-blocking IO pipeline과 blocking IO pipeline 사이의 가장 큰 차이는 underlying channel(socket/file)로부터 data를 어떻게 읽는가임
#### IO pipelines
IO pipeline은 어떤 stream으로부터 data를 읽고 해당 data를 일관성 있는 메시지로 분리. 여기서는 stream을 message로 나누는 component를 Message Reader라고 함  

![message reader](https://user-images.githubusercontent.com/41356074/93659591-c3bead80-fa81-11ea-875c-7dd5b28c9f58.jpg)

blocking IO pipeline은 InputStream과 같은 interface를 사용하는데, 이는 channel로부터 한 번에 한 byte씩 읽고 data가 읽기 준비가 될 때까지 block 됨. 이러한 blocking Message Reader는 stream에 읽기 대상 data가 없는 경우나 일부분만 있을 경우 등에 대해서 처리해줄 필요가 없음

#### Blocking IO Pipeline Drawbacks
위에서처럼 blocking Message Reader가 사용하기 쉬운 대신, message로 나뉘는 각 stream에 대해 별도의 thread를 요구한다는 단점이 있음. 이는 각 stream의 IO interface는 읽기 대상인 data가 생길 때까지 block하기 때문. 어떤 thread가 stream으로부터 읽기를 시도하면, 읽기 대상인 data가 있을 때까지 block  
만약 IO pipeline이 많은 수의 동시 connection을 다뤄야 하는 server의 일부라면, server는 각각의 active ingoing connection에 대해 thread 하나를 필요로 할 것. 이는 server가 약 몇 백개의 동시 connection만 다룬다면 문제가 없지만, 만약 server가 몇 백만의 동시 connection을 다룬다면, 이러한 design에는 문제 발생. 각 thread는 각각의 stack 때문에 32bit JVM에서는 320K, 64bit JVM에서는 640K의 memory를 필요로 하므로 1,000,000개의 thread는 1TB의 memory를 필요로 함  
하지만 thread 수를 제한하기 위해 많은 server가 thread pool을 사용하여 한 번에 일정한 수의 connection으로부터만 message를 읽도록 함. 그러한 connection들이 queue에 들어가서, thread들이 각각의 connection에 대해 queue에 들어온 순서대로 작업을 수행하고 다음은 그러한 동작을 도식으로 나타낸 것  

![blocking io pipeline drawbacks](https://user-images.githubusercontent.com/41356074/93659585-bbff0900-fa81-11ea-980e-59911ddd194b.jpg)

하지만 이러한 design은 각 connection마다 data를 자주 보낼 때 효과적임. 만약 각 connection이 긴 시간동안 비활성화되면, 그러한 비활성화된 connection이 thread pool에 있는 thread들을 block할 것. 이는 server가 느려지고 반응성이 낮아지는 것을 의미  
이러한 문제를 해결하기 위해 thread 수를 늘릴 수 있는데 이는 앞서 말했듯이 thread 수 증가에 따른 자원 낭비를 일으킬 수 있음

### 3) Basic Non-blocking IO Pipeline Design
non-blocking IO pipeline은 하나의 thread를 여러 stream에서 message를 읽는 데 사용. 이는 stream들이 non-blocking mode가 되어야 가능. non-blocking mode에 있을 때, stream에서 data를 읽으러고 하면, 0이나 그 이상의 byte를 반환  
data가 없는 stream을 확인하지 않기 위해 Selector를 이용함. select()를 이용하면 읽을 data가 있는 channel만 반환  

![selector and component](https://media.oss.navercorp.com/user/16758/files/3d7e5e80-3bb6-11ea-855f-171f61c716dc)

### 4) Reading Partial Messages
SelectableChannel을 이용해 data block을 읽으면, 아래 그림처럼 그 data block이 message의 얼만큼을 포함하고 있는지 알 수 없음  

![basic non-blocking io pipeline design](https://user-images.githubusercontent.com/41356074/93659594-c9b48e80-fa81-11ea-8e88-8eb609b2ee4c.jpg)

이러한 partial messages를 다루는 데는 다음 두가지의 어려움이 있음
1. data block에 전체 메시지가 있는지 감지하는 것
2. 나머지 message가 올 때까지 partial message로 어떤 것을 할 것인지  

- data block에 있는 것이 전체 message인지 확인하기 위해서는 Message Reader가 data를 계속 확인해야 함. 만약 data block이 하나 이상의 전체 message를 포함하면, 이 message들은 처리를 위해 pipeline으로 보내짐. 전체 message를 찾는 작업은 자주 반복되므로 이 작업은 최대한 빠르게 진행되어야 함  
- partial message는 나머지 message가 Channel로부터 도착할 때까지 저장되어야 함  
이렇게 full message를 감지하고 partial message를 저장하는 것은 Message Reader가 해야할 일. 서로 다른 Channel 객체로부터 들어온 message data가 섞이는 것을 막기 위해, Channel 별로 Message Reader를 따로 둠  

![a message reader per channel](https://user-images.githubusercontent.com/41356074/72729837-7ed13700-3bd3-11ea-88c1-5620d56c1672.jpg)  

Selector에서 읽기 대상인 data를 가진 Channel instance를 검색한 후, 해당 Channel과 연관된 Message Reader는 data를 읽고 이를 message로 나눔. 이렇게 한 결과로 full message가 읽히면, 이 message는 pipeline으로 보내질 수 있음  
Message Reader는 읽고자 하는 message의 format를 알아야 함


# 10. NIO AsynchronousFileChannel
### 1) 개념
AsynchronousFileChannel은 file을 읽고 쓰는 것을 비동기적으로 할 수 있게 함

### 2) Creating an AsynchronousFileChannel
~~~java
Path path = Paths.get("data/test.xml");

AsynchronousFileChannel fileChannel = AsynchronousFileChannel.open(path, StandardOpenOption.READ);
~~~

### 3) Reading Data
AsynchronousFileChannel로부터 data를 읽는 방법은 다음 두 가지
#### 방법 1 : Reading Data via a Future
첫 번째 매개변수는 ByteBuffer, 두 번재 매개변수는 읽기 시작할 file 내 byte position
~~~java
Future<Integer> operation = fileChannel.read(buffer, 0);
~~~
read() method는 읽기 작업이 다 끝나지 않았어도 곧바로 반환. read()에 의해 반환된 Future instance의 isDone()을 통해 읽기 작업이 언제 끝나는지 확인 가능
~~~java
AsynchronousFileChannel fileChannel = AsynchronousFileChannel.open(path, StandardOpenOption.READ);

ByteBuffer buffer = ByteBuffer.allocate(1024);
long position = 0;

Future<Integer> operation = fileChannel.read(buffer, position);

while(!operation.isDone());

buffer.flip();
byte[] data = new byte[buffer.limit()];
buffer.get(data);
System.out.println(new String(data));
buffer.clear();
~~~
위의 예시는 CPU 활용 면에서 효율적이지 않지만 읽기 작업이 완료될 때까지 어떻게든 기다리긴 해야 함

#### 방법 2 : Reading Data Via a CompletionHandler
읽기 작업이 끝나면, CompletionHandler의 completed()가 호출됨. completed()의 매개변수로 Integer는 읽은 byte수를 나타내고 attachment는 read()로 전달되고 attachment로 어떤 객체를 사용할지는 자유. 만약 읽기 작업이 실패하면, failed()가 대신 호출됨
~~~java
fileChannel.read(buffer, position, buffer, new CompletionHandler<Integer, ByteBuffer>() {
    @Override
    public void completed(Integer result, ByteBuffer attachment) {
        System.out.println("result = " + result);

        attachment.flip();
        byte[] data = new byte[attachment.limit()];
        attachment.get(data);
        System.out.println(new String(data));
        attachment.clear();
    }

    @Override
    public void failed(Throwable exc, ByteBuffer attachment) {

    }
});
~~~
### 4) Writing Data
Reading data와 마찬가지로 두 가지 방법이 있음
#### 방법 1 : Writing Data Via a Future
~~~java
Path path = Paths.get("data/test-write.txt");
AsynchronousFileChannel fileChannel = AsynchronousFileChannel.open(path, StandardOpenOption.WRITE);

ByteBuffer buffer = ByteBuffer.allocate(1024);
long position = 0;

buffer.put("test data".getBytes());
buffer.flip();

Future<Integer> operation = fileChannel.write(buffer, position);
buffer.clear();

while(!operation.isDone());

System.out.println("Write done");
~~~
만약 file이 없으면 java.nio.file.NoSuchFileException 발생하므로 다음과 같이 미리 조치를 해야 함
~~~java
if(!Files.exists(path)){
    Files.createFile(path);
}
~~~
#### 방법 2 : Writing Data Via a CompletionHandler
~~~java
Path path = Paths.get("data/test-write.txt");
if(!Files.exists(path)){
    Files.createFile(path);
}
AsynchronousFileChannel fileChannel = 
    AsynchronousFileChannel.open(path, StandardOpenOption.WRITE);

ByteBuffer buffer = ByteBuffer.allocate(1024);
long position = 0;

buffer.put("test data".getBytes());
buffer.flip();

fileChannel.write(buffer, position, buffer, new CompletionHandler<Integer, ByteBuffer>() {

    @Override
    public void completed(Integer result, ByteBuffer attachment) {
        System.out.println("bytes written: " + result);
    }

    @Override
    public void failed(Throwable exc, ByteBuffer attachment) {
        System.out.println("Write failed");
        exc.printStackTrace();
    }
});
~~~