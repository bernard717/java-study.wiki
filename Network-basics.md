# 1. Basics of Computer Networking
### 1) unique identifiers of network
#### host name
network에 있는 각 장치는 Hostname이라고 알려진 자신만의 이름을 갖게 됨
#### IP address(Internet Protocol address)
Internet에서 각 장치를 구별하기 위해 IANA(Internet Assigned Numbers Authority)에서 IPV4 address를 할당하는데 이러한 논리적 주소를 말함. 길이는 32bits
#### MAC address(Media Access Control address)
NIC(Network Interface Card)와 관련된, 각 host에 부여된 물리적 주소로 공정과정에서 부여됨. 길이는 48bits
#### Port
application과 data를 주고 받을 수 있는 논리적 channel. 각 host는 여러 application을 실행할 수 있고 각 application은 port 번호를 통해 구분. port 번호는 16bit 정수로, 아래와 같이 분류됨  

| port types | range |
-------------|-------|
| well known ports | 0 ~ 1023 
registered ports | 1024 ~ 49151
ephemeral ports | 49152 ~ 65535  

#### Socket
IP address와 Port 번호의 유일한 조합

# 2. Layers of OSI Model
![computer-network-osi-model-layers](https://user-images.githubusercontent.com/41356074/73268262-021b0a00-421e-11ea-913f-cb67c8391df0.png)  

### 1) physical layer
장치 간의 물리적 연결에 관련된 layer이고 bit 형태로 정보 포함. data를 수신할 때, physical layer는 signal을 받아 이를 0과 1로 바꿔 datalink layer로 보냄
#### physical layer의 기능
* bit synchronization
* bit rate control
* physical topologies
* transmission mode

### 2) datalink layer
message의 node to node 전송을 책임지는 layer로, physical layer 위의 node로부터 다른 node로 오류 없이 data가 전송되도록 함. packet이 network에 도착하면, MAC address를 통해 Host에게 그 packet을 전달하는 것이 datalink layer의 역할. datalink layer는 LLC(Logical Link Control)과 MAC(Media Access Control)의 두 sub layer로 나뉠 수 있음  
network layer에게 받은 packet은 NIC(Network Interface Card)의 frame size에 맞게 frame으로 나뉘고, datalink layer는 수신자와 송신자의 MAC 주소를 header에 넣음  

### 3) Network layer
network layer는 한 host에서 다른 network에 있는 host로의 data 전송을 맡음. 또한, packet 전송의 최단 경로를 선택하는 packet routing도 수행. 수신자와 송신자의 IP 주소는 network layer의 header에 위치. 다음은 network layer의 기능
* routing : network layer protocol은 source에서 destination까지 어떤 경로가 적합한지 결정하는데, 이를 routing이라고 함
* logical addressing : internet에서 각 장치를 구별하기 위해 network layer가 논리적 주소를 결정함

### 4) Transport layer
transport layer는 완전한 message의 end to end 전송을 수행. 즉, host 내에 구동된 process 사이의 연결을 확립하는 것. 
#### At sender's side
transport layer는 상위 layer로부터 data를 받아 segmentation과 flow & error control을 수행. 또한, header에 source와 destination의 port 번호를 붙여 network layer로 forwarding. 송신자는 수신자 application의 port 번호를 알아야 함
#### At receiver's side
transport layer에서는 header의 port 번호를 읽고 알맞은 application에 data를 forwarding. sequencing과 segmented data를 재조립하는 역할 수행
#### transport layer의 기능
* segmentation and reassembly : session layer로부터 받은 message를 더 작은 단위로 나눔. 각 segment가 header를 포함하고, destination의 transport layer에서는 이를 다시 재조립함
* service point addressing : 알맞은 process로 전송되도록 하기 위해 transport layer는 service point address, 즉 port 번호를 header에 포함
#### transport layer에 의해 제공되는 서비스
* connection oriented service : 3단계 process로, 각 단계는 연결 성립, data 교환, 종료 및 연결 해제를 말함. 이러한 종류의 전송에서는, 수신자가 packet을 받으면 송신자에게 acknowledgement를 전송. 이러한 전송은 신뢰성이 높고 안전
* connection less service : 1단계 process로, data 교환만을 포함. 이러한 종류의 전송에서는, 수신자가 packet을 받아도 acknowledgement를 보내지 않음. 장치 간의 더 빠른 통신을 가능케 하지만 신뢰성이 낮음
#### 특징
transport layer는 OS에 의해 실행되므로 OS의 일부분이고, system call을 통해 application layer와 통신함 

# 3. TCP/IP Model
![tcpAndOSI](https://user-images.githubusercontent.com/41356074/73271820-a607b400-4224-11ea-910b-8a755bd93573.png)
### 1) Network Access Layer
OSI model의 physical layer과 datalink layer의 조합으로, hardware addressing을 담당하고 이 layer의 protocol은 data의 물리적 전송을 수행
### 2) Internet Layer
전체 network에서 data의 논리적 전송을 담당하는 protocol 포함
#### 주요 protocol
* IP : packet header에 있는 IP address를 통해 source host에서 destination host로 packet을 전송하는 역할. IPv4와 IPv6가 있음
* ICMP : Internet Control Message Protocol로, IP datagram에 캡슐화되어 있는데, host에게 network 문제에 대한 정보를 제공하는 역할
* ARP : Address Resolution Protocol로, 알려진 IP address를 통해 hardware address를 찾는 역할
### 3) Host to Host Layer
OSI model의 transport layer과 유사함. end-to-end 통신과 data의 오류 없는 전송을 담당. 
#### 주요 protocol
* TCP : Transmission Control Protocol로, end system 사이의 신뢰성 높고 오류 없는 통신 제공
* UDP : User Datagram Protocol로, connection less protocol
### 4) Process Layer
OSI model의 application, presentation, session layer에 해당하며, node-to-node 통신을 책임지고, user-interface 명세에 관련됨
#### 주요 protocol
* HTTP and HTTPS : Hypertext transfer protocol로, web browser와 server 사이의 통신을 관리하기 위해 World Wide Web에 의해 사용됨.  HTTPS는 HTTP-Secure을 나타냄
* SSH - Secure Shell로, Telnet과 비슷한 terminal emulations software임. Telnet보다 선호되는 이유는 암호화된 연결을 유지할 수 있게 해주기 때문

# 4. Port
### 1) TCP/IP에서 port에 의한 통신 및 식별
각 process는 추상적인 port라는 개념을 통해 TCP/UDP 통신을 하게 됨. 컴퓨터 내에서 process는 socket address에 의해 식별되는데, 이 socket address는 IP address(host 식별)와 Port address(process 식별)로 구성됨
### 2) 임시 port 번호
일반적으로 server쪽과는 달리 client쪽에서는 port 번호를 신경쓰지 않고, 해당 host 내에서 유일한가 여부만 신경씀
### 3) port 번호 길이와 전달
port 번호는 16bit의 길이를 가지며, UDP header/TCP header 내에 포함되어 전달됨

# 5. Socket
### 1) 개념
원격 및 동일 host 간 process-to-process 통신 기능을 범용화시킨 추상적인 port를 말함
### 2) socket I/O vs file I/O
socket은 일반적인 표준 file고 관련된 system call을 사용하지 않고 자체적인 socket system call 사용
### 3) socket과 TCP 통신
client의 process는 socket을 생성할 때, server의 IP 주소, port 번호를 명시하고 TCP 연결 요청을 하면, server의 process는 그 응답으로 server용 socket을 생성하고 이를 통해 약 socket간 TCP 연결 회선이 확립됨

# 6. UDP
### 1) TCP와의 비교
TCP가 transport layer의 대표적인 protocol로서 대부분의 Internet service에서 사용되고, 안전하고 신뢰성 높은 전송을 보장하지만 overhead과 latency를 발생시킨다는 단점이 있음. UDP는 computer gaming, streaming service 등의 실시간 서비스에 주로 사용됨. error checking을 하지 않기 때문에 bandwidth를 아낄 수 있음
### 2) UDP header
![UDP-header](https://user-images.githubusercontent.com/41356074/73273346-2b8c6380-4227-11ea-8615-646d9791fa59.png)  

TCP의 header는 20-60byte인데 반해, UDP는 8byte의 고정길이 header를 가짐. port 번호는 16bit로, 0-65535의 번호를 가질 수 있으며, 이를 통해 user request나 process를 구별할 수 있음
#### 구성요소
* source port : source의 port 번호
* destination port : destination의 port 번호
* length : header와 data 길이의 합
* checksum : 값이 0이면, 수신 측은 checksum 계산 안 함. checksum 계산 대상은 <가상 header, 실제 header, data, padding>
#### checksum이란
간단하게 error를 검출하는 방법으로, 송신 측에서 전송할 data를 16bit word 단위로 나눈 후, 1의 보수를 취해 합한 결과를 전송함. 수신 측에서 message를 16bit word 단위로 나눈 후 1의 보수를 취해 더했을 때 결과가 0이면 오류가 없는 것이고 1이면 오류가 있는 것. TCP header checksum은 필수, UDP header checksum은 선택 사항