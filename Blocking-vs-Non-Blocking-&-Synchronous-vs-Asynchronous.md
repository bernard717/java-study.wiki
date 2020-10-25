# 1. 기본 개념
## 1) Synchronous vs Asychronous
### Sync
동기는  두 가지 이상의 대상(method, application 등)이 서로 시간을 맞춰 행동하는 것이다. 
#### A와 B의 시작 시간 또는 종료 시간이 같은 경우
![동기 예시1](https://user-images.githubusercontent.com/41356074/97108363-7bde1680-1710-11eb-90f8-a44e40ba7926.jpg)
* A, B thread가 동시에 작업을 시작하는 경우 (e.g. java CyclicBarrier)
* method return 시간과 결과를 전달 받는 시간이 일치하는 경우

#### A가 끝나는 시간과 B가 시작하는 시간이 같은 경우
![동기 예시2](https://user-images.githubusercontent.com/41356074/97108365-7f719d80-1710-11eb-9765-84d008cdb45e.jpg)
* java synchronized block
* java BlockingQueue

### Async
비동기는 동기와 반대로 대상들이 서로 시간을 맞추지 않는 것을 말한다. 

## 2) Blocking vs Non-Blocking
blocking/non-blocking의 관점은 위와 다르다. 이는 직접 제어할 수 없는 대상을 처리하는 방법에 따라 나눈다. 직접 제어할 수 없는 대상은 대표적으로 I/O, multi-thread 동기화가 있다.

### Blocking
Blocking은 직접 제어할 수 없는 대상의 작업이 끝날 때까지 제어권을 돌려받지 못하는 상태를 유지하는 것이다. 예를 들어 호출자가 I/O를 요청했을 때, I/O 처리가 완료될 때까지 호출자는 아무것도 하지 못하고 기다리는 것을 말한다.

### Non-Blocking
Non-blocking에서는 직접 제어할 수 없는 대상이 작업을 완료하지 않아도 제어권을 곧바로 돌려받는 것을 말한다. 예를 들어, 호출하는 함수가 I/O를 요청한 후 I/O 처리 완료 여부와 관계 없이 자신의 작업을 수행하는 것이다.

# 2. 예제
## 1) application 관점에서 Sync/Async
예를 들어, 물건을 주문하는 기능에서 물건을 주문하는 데 0.5초, 메일을 발송하는 데 2초가 소요된다고 하자. 동기와 비동기는 이를 처리하는 시간이 서로 다르다.
* Sync 응답 속도 = 2.5초
* Async 응답 속도 = (0.5 + a)초 // 메일 발송을 Async로 처리했기 때문

## 2) I/O 관점
### Synchronous Blocking I/O
![synchronous blocking io](https://user-images.githubusercontent.com/41356074/97108592-efccee80-1711-11eb-962d-52c376f52b80.jpg)

~~~java
device = IO.open()
# 이 thread는 데이터를 읽을 때까지 아무 일도 할 수 없음
data = device.read()
print(data)
~~~
* synchronous: kernel에서 read() method를 return하는 시간과 user space에서 결과를 받는 시간이 일치
* blocking: kernel의 작업이 완료될 때까지 user space는 대기

### Synchronous Non-Blocking I/O
![synchronous non-blocking io](https://user-images.githubusercontent.com/41356074/97108594-f196b200-1711-11eb-9207-059a5a5db241.jpg)

~~~java
device = IO.open()
ready = False
while not ready:
    print("There is no data to read!")

    # 다른 작업을 처리할 수 있음

    # while 문 내부의 다른 작업을 다 처리하면 데이터가 도착했는지 확인한다.
    ready = IO.poll(device, IO.INPUT, 5) 
data = device.read()
print(data)
~~~
* synchronous: kernel에서 read() method를 return하는 시간과 user space에서 결과를 받는 시간이 일치
* non-blocking: kernel이 작업 완료 여부와 관계 없이 제어권을 바로 user space에게 반환하여 user space는 자신의 작업을 수행함. kernel의 작업이 완료되면, 작업 결과를 user space(application)에 반환

### Asynchronous Non-Blocking I/O
![asynchronous non-blocking io](https://user-images.githubusercontent.com/41356074/97108595-f3607580-1711-11eb-907f-11a80a0dacf8.jpg)

~~~java
ios = IO.IOService()
device = IO.open(ios)

def inputHandler(data, err):
    "Input data handler"
    if not err:
        print(data)

device.readSome(inputHandler)
# 이 thread는 데이터가 도착했는지 신경쓰지 않고 다른 작업을 처리할 수 있다.
ios.loop()
~~~
* asynchronous: readSome() method가 return하는 시간과 user space가 kernel로부터 결과를 받는 시간이 다름. 즉, user space에서는 kernel에게 계속해서 완료 여부를 확인하지도 않음
* non-blocking: kernel이 작업 완료 여부와 관계 없이 제어권을 바로 user space에게 반환하여 user space는 자신의 작업을 수행함. kernel의 작업이 완료되면, 작업 결과를 user space(application)에 반환









