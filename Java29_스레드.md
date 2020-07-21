* 멀티 프로세스     
  쉽게 얘기해서 여러가지 일을 동시에 하는 것.     
  예를 들어 컴퓨터에서 음악을 들으먼서 워드 프로그램을 사용하고, 파일을 전송하는 것.     
     
* 스레드란?     
  하나의 프로세스에서 다시 여러가지 일을 하는 것.      
  예를 들어 채팅 프로그램(프로세스)에서 채팅을 하면서 파일을 전송하는 것.     
          
* 자바에서의 스레드    
  객체 하나를 n개의 스레드가 공유하는 방식,     
  객체 하나당 하나의 스레드가 존재하는 방식이 있다.    
    
* 문법    
  Runnable을 이용한 Thread     
  Runnable 인터페이스를 생성하고, 객체를 생성한 다음,      
  그 객체를 스레드 매개변수 안으로 넣어서 실행 시킨다.      
      
  사용법
  ``` pulbic class ThreadTest implements Runnalbe //Runnable이라는 인터페이스를 생성```     
  ``` public void run() //run 메소드를 만들어 실행 해야 할 작업들을 구현한다. ```      
      
  Thread 클래스 상속을 통한 Thread     
  thread 클래스를 상속받아서 바로 실행시킨다.    
       
  사용법    
  ``` public class Thread extends Thread //Thread에서 상속을 받는 Thread를 생성 ```    
  ``` public void run() // run 메소드를 만들어 실행 해야 할 작업들을 구현한다.   ```        
       
* 멀티스레드 문법   
  객체 1개, 스레드 n개      
  Multi_Main, Multi_Thread 코드 참조.    
      
  객체 1개, 스레드 1개    
  Multi_Main2, Multi_Thread2 코드 참조.    
     
* synchronized     
  하나의 객체에 n개의 스레드가 진행될 경우,    
  인스턴스 변수를 스레드에서 공유하게 되어,       
  값에 영향을 미친다.    
  이때 사용할수 있는것이 synchronized이다.      
  synchronized는 먼저 수행되는 스레이드의     
  모든 작업이 끝날때 까지 다른 스레드는 대기한다.    
         