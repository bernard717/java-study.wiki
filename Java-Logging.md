# 1. Java Logging: Overview
### 1) Overview
모든 logging은 Logger instance에 의해 실행된다. Logger는 log 대상 data를 LogRecord에 모으고 이 LogRecord는 Handler에게 전달된다. Handler는 LogRecord로 어떤 것을 할지 결정한다. 예를 들어, LogRecord는 disk에 쓰일 수 있고, 네트워크를 통해 감시 시스템으로 전송될 수도 있다.  
Logger, Handler 모두 Filter를 통해 LogRecord를 전달할 수 있는데, 이 Filter는 LogRecord를 전달할지 안 할 지를 결정한다. Handler는 Formatter도 이용할 수 있는데 이 Formatter는 LogRecord를 외부 disk나 system으로 보내기 전에 문자열로 format하는 역할을 한다.  

![overview of the core components](https://user-images.githubusercontent.com/41356074/74737859-0c6a7a00-5299-11ea-9753-df5115aeeb73.jpg)  

### 2) Log Level
어떤 메시지를 logging 하면, 그 메시지는 항상 특정 log level로 logging 된다. 그 level은 그 메시지가 얼마나 중요한지 결정하는 integer이다. 그 숫자가 클수록 더 중요한 메시지라는 것을 의미한다.  
Logger는 최소한의 log level을 설정해 놓고 해당 level보다 낮은 메시지는 Handler에게 전달하지 않을 수 있다. Filter와 같은 역할을 하는 기능이지만 Filter는 아니다.

### 3) Logger Hierarchy
Logger instance는 계층으로 구성되어 있다. 계층에서 낮은 데 위치한 Logger는 계층 내 조상에게 메시지를 전달한다. 그래서 log level과 메시지가 Logger 계층 내에서 필터링 되거나 switch on/off 될 수 있다. 

### 4) LogManager
LogManager는 Logger 계층을 갖고 있고 global logging configuration이다. 자세한 것은 이후에 설명

# 2. Java Logging: Basic Usage
### 1) 사용 예시
Java Logging API를 사용하는 가장 보편적인 방법은 logging 해야 하는 각 class에 Logger를 만드는 것이다. 이 instance는 주로 static, final로 생성하는데 이를 통해 class 내의 모든 instance들이 같은 Logger instance를 사용하도록 한다. 
~~~java
public class LoggingExamples {

    private static final Logger logger =
        Logger.getLogger(LoggingExamples.class.getName());

}
~~~
위의 예시에서는 Logger의 이름으로 class의 이름을 사용하였다. Logger의 이름은 Logger.getLogger() method의 문자열 인자로 전달된다. 한 번 초기화되고 나면, Logger의 다양한 logging method를 호출할 수 있다.  
code 내의 다양한 곳에 logging을 위한 code를 넣을 수 있다. 예를 들어, 일반적인 debug 추적용 logging은 method 호출의 처음과 끝에 entering(), exiting()을 두어 호출되도록 할 수 있다. 또한 exception이 발생했을 때 logging 하고 싶으면 catch문 안에 넣을 수도 있다. 
~~~java
public class LoggingExamples {

    private static final Logger logger =
        Logger.getLogger(LoggingExamples.class.getName());


    public void doIt() {
        logger.entering(getClass().getName(), "doIt");

        try{
            //... something that can throw an exception
        } catch (Exception e) {
            logger.log(Level.SEVERE, "Error doing XYZ", e);
        }

        logger.exiting(getClass().getName(), "doIt");
    }

}
~~~

# 3. Java Logging: Logger
### 1) Logger 생성
다음은 logger 생성 방법
~~~java
Logger logger = Logger.getLogger("myLogger");
~~~
getLogger() method에 인자로 전달된 문자열이 생성할 logger의 이름이다. 이름은 마음대로 지을 수 있지만, 그 이름이 Logger 계층 내에서 어디에 위치한 지를 나타낸다. 모든 마침표(.)가 계층 내에서 가지 역할을 한다고 보면 된다. 
~~~
myApp
myApp.user
myApp.admin
myApp.admin.import.user
~~~
위의 이름들은 다 유효한데, 이를 통해 계층을 알 수 있다. myApp이 계층 최상에 위치한 것이고 myApp.user와 myApp.admin이 myApp의 children이다.  
Logger의 이름은 getName()을 통해 얻을 수 있다. 
~~~java
String name = logger.getName();
~~~
일반적으로, Logger를 생성하는 class의 이름에 package 이름을 붙여서 logger의 이름으로 설정한다.
~~~java
Logger logger = Logger.getLogger( MyClass.class.getName() );
~~~
### 2) Logging Messages
Logger를 이용해 message를 logging 하기 위해 다음과 같이 많은 logging method를 이용할 수 있다. 
~~~java
log  (Level level, String message);
log  (Level level, String message, Object param1);
log  (Level level, String message, Object[] params);

log  (Level level, String message, Throwable t);

log  (LogRecord record);

logp (Level level, String sourceClass, String sourceMethod, String msg);
logp (Level level, String sourceClass, String sourceMethod, String msg,
    Object param1);
logp (Level level, String sourceClass, String sourceMethod, String msg,
    Object[] params);
logp (Level level, String sourceClass, String sourceMethod, String msg,
    Throwable t);

logrb(Level level, String sourceClass, String sourceMethod,
    String bundle, String msg);
logrb(Level level, String sourceClass, String sourceMethod,
    String bundle, String msg, Object param1);
logrb(Level level, String sourceClass, String sourceMethod,
    String bundle, String msg, Object[] params);
logrb(Level level, String sourceClass, String sourceMethod,
    String bundle, String msg, Throwable t);


entering(String sourceClass, String sourceMethod);
entering(String sourceClass, String sourceMethod, Object param1);
entering(String sourceClass, String sourceMethod, Object[] params);

exiting (String sourceClass, String sourceMethod);
exiting (String sourceClass, String sourceMethod, Object result);

fine    (String message);
finer   (String message);
finest  (String message);

config  (String message);
info    (String message);
warning (String message);
severe  (String message);

throwing(String sourceClass, String sourceMethod, Throwable t);
~~~
### 3) The log() Methods
log() method들은 특정 log level의 메시지를 logging 한다. log level은 Level 상수 중 하나를 선택해 parameter로 전달된다.  
~~~java
Logger logger = Logger.getLogger("myLogger");

logger.log(Level.SEVERE, "Hello logging");
~~~
#### 결과
~~~
08-01-2012 14:10:43 logging.LoggingExamples main
SEVERE: Hello logging
~~~
어떤 log() method는 object를 parameter로 사용할 수 있다. 메시지에 object parameter가 합쳐지는 것은 메시지가 Filter에 의해서 또는 log level이 너무 낮아서 필터링 되지 않는 이상 가능하다. 
~~~java
logger.log(Level.SEVERE, "Hello logging: {0}, {1}", new Object[] {"P1", "P2"});
~~~
#### 결과
~~~
08-01-2012 14:45:12 logging.LoggingExamples main
SEVERE: Hello logging: P1, P2
~~~
다음은 Throwable을 logging 하는 예시
~~~java
logger.log(Level.SEVERE, "Hello logging", new RuntimeException("Error"));
~~~
#### 결과
~~~
08-01-2012 14:54:29 logging.LoggingExamples main
SEVERE: Hello logging
java.lang.RuntimeException: Error
	at logging.LoggingExamples.main(LoggingExamples.java:18)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25)
	at java.lang.reflect.Method.invoke(Method.java:597)
	at com.intellij.rt.execution.application.AppMain.main(AppMain.java:120)
~~~
### 4) The logp() Methods
logp() method는 log() method와 거의 유사하지만, 두 개의 parameter(sourceClass, sourceMethod)를 추가로 필요로 한다. 이 두 개의 parameter를 통해 log 메시지가 어느 class, method에서 만들어진 것인지 알리는 것이다. 

### 5) The logrb() Methods
logrb() method 또한 log() method와 거의 유사하지만, resource bundle로부터 log 메시지를 얻을 수 있다는 점이 다르다. resource bundle은 property file처럼 <key, value> 쌍을 포함하는 텍스트 집합이다. 각 file은 같은 key 집합을 가지고 그에 따른 value는 다른 언어로 되어있다. 여기에선 깊게 다루지 않는다. 
~~~java
logger.logrb(Level.SEVERE, "logging.LoggingExamples", "main",
        "resources.myresources", "key1");
~~~
위의 예시에서는 key1이라는 key를 통해 resources.myresources라는 이름의 resource bundle에서 메시지를 찾아낸다. 만약 해당 resource bundle에 key1이라는 key가 없으면, 그 key의 값, 즉 key1이 메시지로서 logging 된다. 
#### 결과
~~~
08-01-2012 17:14:39 logging.LoggingExamples main
SEVERE: This is message 1
~~~
#### resource bundle(property file) 예시
~~~
key1 : This is message 1
key2 : this is message 2
~~~

### 6) Adding and Removing Handlers
addHandler() method를 이용해서 Logger에 Handler를 더할 수 있다. 
~~~java
Logger logger = Logger.getLogger("myLogger");

logger.addHandler(new ConsoleHandler());

logger.logrb(Level.SEVERE, "logging.LoggingExamples", "main", "resources.myresources", "key1");
~~~
하나의 Logger는 여러 Handler를 가질 수 있고, logging 할 때, 메시지들은 모든 Handler에 전달된다. getHandlers() method를 통해 Logger의 모든 Handler를 얻을 수 있다. 
~~~java
Handler[] handlers = logger.getHandlers();
~~~
removeHandler() method를 통해 Handler를 삭제할 수도 있다. 
~~~java
Logger logger = Logger.getLogger("myLogger");

Handler handler = new ConsoleHandler();

logger.addHandler(handler);

logger.remove(handler);
~~~

### 7) Setting a Log Filter
Logger에 Filter를 설정해서 전체 LogRecord 중에서 Logger의 Handler에 전달될 LogRecord를 정하도록 할 수 있다. setFilter() method를 이용해 Logger에 Filter를 설정할 수 있다. 
~~~java
Filter filter = new MyFilterImpl();

logger.setFilter(filter);
~~~
getFilter() method로 Filter를 얻을 수 있다. 
~~~java
Filter filter = logger.getFilter();
~~~

### 8) Setting the Log Level
Handler로 전달될 메시지의 최소 log level을 정할 수 있다. 
~~~java
Logger logger = Logger.getLogger("myLogger");

logger.setLevel(Level.INFO);
~~~
위의 예시에서는, Handler로 전달할 메시지의 최소 log level을 Level.INFO로 설정한 것이다. getLevel() method를 통해 Logger의 log level을 확인할 수 있다.
~~~java
logger.getLevel();
~~~
어떤 log level을 가진 메시지를 logging 하고자 할 때 가능 여부를 isLoggable() method를 통해 확인할 수 있다.
~~~java
boolean isInfoLoggable = logger.isLoggable(Level.INFO);
~~~

### 9) Parent Logger
계층 내의 parent Logger를 얻기 위해서는 getParent() method 사용
~~~java
Logger parent = logger.getParent();
~~~
logging 할 때, parent logger를 사용할지 하지 않을지도 결정할 수 있다. 아래 예시에서는 parent Logger의 Handler로 log 메시지를 전달하지 않도록 하는 것이다.
~~~java
logger.setUseParentHandlers(false);
~~~
logger가 parent logger의 Handler에 메시지를 전달하는지 확인하기 위해 getUseParentHandlers() method 사용
~~~java
boolean useParentLogger = logger.getUseParentHandlers();
~~~

# 4. Java Logging: Logger Hierarchy
### 1) 개념
다음은 'com.jenkov.web'이라는 이름을 가진 logger를 생성하는 예시이다. 
~~~java
Logger logger  = Logger.getLogger("com.jenkov.web");
~~~
위의 logger는 다음의 3개의 parent를 가지게 된다. 
~~~
""
"com"
"com.jenkov"
~~~
![logger hierarchy](https://user-images.githubusercontent.com/41356074/74745309-0d0a0d00-52a7-11ea-9239-c95f49b139ad.jpg)  

위의 예시처럼 계층 별로 Logger가 존재하도록 하기 위해서는 각각에 대해 초기화를 해줘야 한다. 만약 각각에 대한 초기화 없이 'com.jenkov.web'이라는 이름을 가진 logger만 생성하면 그 logger에 대해 getParent() method를 호출해도 ""의 이름을 가지는 Logger가 return 될 것이다. 따라서 위와 같은 logger hierarchy를 얻기 위해서는 다음과 같이 해야 한다.
~~~java
Logger logger  = Logger.getLogger("");
Logger logger1 = Logger.getLogger("com");
Logger logger2 = Logger.getLogger("com.jenkov");
Logger logger3 = Logger.getLogger("com.jenkov.web");
~~~

### 2) Filters and Handlers in the Logger Hierarchy
만약 logger가 filter set을 가지고 있으면, 메시지가 Logger에게 전달될 때 Logger의 Filter를 통하게 된다. Filter는 메시지를 받아들이거나(accept) 거절할(reject) 수 있다. 만약 메시지를 받아들이면, 메시지는 Logger의 Handler set에 전달된다. 만약 Filter 자체가 없으면, 모든 메시지를 받아들인다.  
만약 Filter가 메시지를 받아들이면, 메시지는 parent Logger의 Handler에게도 전달된다. 그러나 계층을 통해 메시지가 전달될 때는 parent Logger의 Filter를 거치지는 않는다.  

![filter hierarchy](https://user-images.githubusercontent.com/41356074/74746243-763e5000-52a8-11ea-9b89-7f757066b51b.jpg)  

~~~java
Logger logger      = Logger.getLogger("");
Logger logger1     = Logger.getLogger("1");
Logger logger1_2   = Logger.getLogger("1.2");

logger1    .addHandler(new ConsoleHandler());
logger1_2  .addHandler(new ConsoleHandler());

logger     .info("msg:");
logger1    .info("msg: 1");
logger1_2  .info("msg: 1.2");
~~~
#### 결과
첫 번째 메시지는 root Logger에 의해 한 번만 logging 되고, 두 번째 메시지는 1 Logger와 root Logger에 의해 두 번 logging되는 것을 확인할 수 있다. 
~~~
14-01-2012 10:32:41 java.util.logging.LogManager$RootLogger log
INFO: msg:
14-01-2012 10:32:42 logging.LoggingExamples main
INFO: msg: 1
14-01-2012 10:32:42 logging.LoggingExamples main
INFO: msg: 1
14-01-2012 10:32:42 logging.LoggingExamples main
INFO: msg: 1.2
14-01-2012 10:32:42 logging.LoggingExamples main
INFO: msg: 1.2
14-01-2012 10:32:42 logging.LoggingExamples main
INFO: msg: 1.2
~~~
#### 계층의 중간 Logger에 filter 추가
해당 filter는 중간 Logger에 전달되는 메시지는 모두 거절하는 filter
~~~java
Logger logger      = Logger.getLogger("");
Logger logger1     = Logger.getLogger("1");
Logger logger1_2   = Logger.getLogger("1.2");

logger1.addHandler  (new ConsoleHandler());
logger1_2.addHandler(new ConsoleHandler());

logger1.setFilter(new Filter() {
    public boolean isLoggable(LogRecord record) {
    return false;
    }
    });

logger     .info("msg:");
logger1    .info("msg: 1");
logger1_2  .info("msg: 1.2");
~~~
#### 결과
~~~
14-01-2012 11:33:21 java.util.logging.LogManager$RootLogger log
INFO: msg:
14-01-2012 11:33:21 logging.LoggingExamples main
INFO: msg: 1.2
14-01-2012 11:33:21 logging.LoggingExamples main
INFO: msg: 1.2
14-01-2012 11:33:21 logging.LoggingExamples main
INFO: msg: 1.2
~~~

### 3) Log Levels of Loggers in the Hierarchy
각 Logger에 대해 logging 할 메시지의 log level을 설정할 수 있다. 만약 Logger가 특정 log level set을 가지면, 그 level보다 낮은 메시지는 무시된다. 그리고 그 log level보다 낮은 메시지는 Logger 계층의 상위 Logger로 전달되지도 않는다. Filter는 낮은 log level의 메시지를 상위 Logger로 전달한다는 점에서 다르다. 
#### 계층 가운데의 Logger가 최소 log level을 Warning set으로 설정된 상황
~~~java
Logger logger      = Logger.getLogger("");
Logger logger1     = Logger.getLogger("1");
Logger logger1_2   = Logger.getLogger("1.2");

logger1  .setLevel(Level.WARNING);

logger     .info("msg:");
logger1    .info("msg: 1");
logger1_2  .info("msg: 1.2");
~~~
#### 결과
log level INFO가 WARNING보다 덜 중요한 level이기 때문에 가운데 logger로 전달되는 메시지는 모두 무시되고 상위 계층으로 전달되지도 않는다.  
또한 맨 아래 Logger 또한 메시지를 무시하고 상위 Logger로 전달하지도 않는데, 이는 child Logger가 log level set을 설정하지 않을 경우, parent Logger의 log level set을 상속하기 때문이다. 
~~~
14-01-2012 13:25:32 java.util.logging.LogManager$RootLogger log
INFO: msg:
~~~
![how log levels work in the Logger hierarchy](https://user-images.githubusercontent.com/41356074/74791569-25594680-52fe-11ea-8810-5f0a959cde30.jpg)  

#### bottom Logger의 INFO 메시지는 logging 할 수 있게 하려면?
~~~java
Logger logger      = Logger.getLogger("");
Logger logger1     = Logger.getLogger("1");
Logger logger1_2   = Logger.getLogger("1.2");

logger1  .setLevel(Level.WARNING);
logger1_2.setLevel(Level.INFO);

logger     .info("msg:");
logger1    .info("msg: 1");
logger1_2  .info("msg: 1.2");
~~~
#### 결과
bottom Logger에서는 INFO 메시지가 logging 되지만, 여전히 상위 Logger로 전달되지는 않는다. middle Logger가 WARNING log level set을 가지고 있기 때문에 해당 메시지들은 모두 무시하기 때문이다. 
~~~
14-01-2012 13:30:27 java.util.logging.LogManager$RootLogger log
INFO: msg:
14-01-2012 13:30:27 logging.LoggingExamples main
INFO: msg: 1.2
~~~

# 5. Java Logging: Log Levels
### 1) built-in log levels
* SEVERE
* WARNING
* INFO
* CONFIG
* FINE
* FINER
* FINEST  

### 2) 사용법
java.util.logging.Level class에 위에 있는 log level들을 상수로 갖고 있으므로 이를 이용하면 된다. 
~~~java
logger.log(Level.SEVERE, "A severe message!");
~~~

### 3) Filtering Messages
위에서 살펴본 것처럼 Logger의 log level을 설정함으로써 그보다 낮은 log level을 가진 메시지를 logging 하지도, 상위 계층으로 전달하지도 않게 할 수 있다. 
~~~java
logger.setLevel(Level.WARNING);
~~~

# 6. Java Logging: Formatters
### 1) 개념
Java Logging API의 Handler는 LogRecord를 외부 시스템에 write하기 전에 format을 맞추기 위해 java.util.logging.Formatter을 사용한다. Java에는 Formatter의 subclass 두 개가 있는데 이는 SimpleFormatter, XMLFormatter이다.  
java.util.logging.Formatter class를 상속함으로써 자신만의 Formatter class를 다음과 같이 만들 수 있다. 
~~~java
public class MyFormatter extends Formatter {

    @Override
    public String format(LogRecord record) {
        return record.getLevel() + ":" + record.getMessage();
    }
}
~~~
subclass는 반드시 abstract format() method를 overriding 해야 한다. format() method로 반환한 String은 Handler에 의해 외부 시스템으로 전달된다. 

# 7. Java Logging: Filters
### 1) logger에 filter 설정하는 방법
~~~java
Filter filter = new MyFilter();

logger1.setFilter(filter);
~~~
### 2) filter interface
isLoggable() method가 false를 반환하면, 해당 LogRecord는 logging 되지 않고 true를 반환하면 LogRecord가 주어진 Logger의 Handler에게 전달된다. 
~~~java
public interface Filter {
    public boolean isLoggable(LogRecord record);
}
~~~
### 3) customizing filter
아래의 예시에서는 항상 false를 반환하기 때문에 모든 메시지를 거절한다. isLoggable() method를 수정함으로써 filter를 customizing 할 수 있다. 
~~~java
public class MyFilter implements Filter {
    public boolean isLoggable(LogRecord record) {
        return false;
    }
}
~~~

# 8. Java Logging: Handlers
### 1) 개념
Handler는 외부 시스템으로 실질적으로 logging을 담당하는 구성 요소이다. 하나의 Logger에 여러 Handler를 설정할 수 있다. 메시지가 Logger를 통해 logging되면, Filter에 의해 거절되거나 Logger의 최소 log level에 미치지 못하지 않는 한, 메시지는 최종적으로 Handler에게 전달된다. 다음은 Logger에 Handler를 붙이는 방법이다.
~~~java
logger.addHandler(new ConsoleHandler());
~~~

### 2) Handlers and Formatters
다음은 Handler에 Formatter를 설정하거나 Handler의 Formatter를 얻는 방법
~~~java
ConsoleHandler handler = new ConsoleHandler();

handler.setFormatter(new SimpleFormatter());

Formatter formatter = handler.getFormatter();
~~~

### 3) Built-in Handlers
#### ConsoleHandler
ConsoleHandler는 모든 메시지는 System.err로 logging 한다. ConsoleHandler는 System.err로 write하기 전에 메시지를 formatting 하는 데 기본적으로 SimpleFormatter를 사용한다. 
~~~java
ConsoleHandler handler = new ConsoleHandler();
~~~
#### FileHandler

#### StreamHandler

#### SocketHandler

#### MemoryHandler

# 9. Java Logging: LogRecord
### 1) 개념
LogRecord class는 Logger로 logging된 메시지를 감싸는 역할을 한다. Logger에 직접적으로 LogRecord를 logging 할 수도 있고, LogRecord에 logging 된 것을 Logger가 감싸도록 할 수도 있다.  
LogRecord가 Logger에 전달되거나 Logger 내부에서 LogRecord를 만들면, Filter, Handler를 거쳐 상위 Logger로도 전달된다. 
### 2) LogRecord의 getter methods
아래의 getter method들은 Filter 등에서 LogRecord가 logging 되어야 하는지 아닌 지를 결정하는 데 사용한다. 
~~~java
getLevel()              // log level of the message
getLoggerName()         // LogRecord를 logging한 Logger의 이름
getMessage()            // logging된 메시지
getMillis()             // LogRecord가 기록된 시간(ms) 반환
getParameters()         // 메시지에 삽입된 parameter 반환
getResourceBundle()
getResourceBundleName()
getSequenceNumber()
getSourceClassName()
getSourceMethodName()
getThreadID()
getThrown()
~~~

















