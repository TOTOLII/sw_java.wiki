* 자바 네트워크    
  다른 언어에 비해 네트워크 기능이 뛰어난 언어이다.    
  많은 클래스가 제공되고, 유용한 클래스만 사용하면 된다.    
      
  1. InetAdress    
       
     호스트의 IP주소를 비슷한 네트워크 상의 정보를 얻어오는 클래스이다.     
     InetAdress_MainClass, InetAdress 참조.   
       
   2. URL 클래스      
      
      DNS를 통한 IP정보를 이용하여, URL 객체를 만든 후 네트워크 접속 및 URL정보를 얻어온다.    
      DNS는 아이피와 주소 문자열을 맵핑해 주는 것이다.     
      
   3. URLConnection 클래스     
       
      추상 클래스로 URL객체로 부터 생성된다.      
      URL클래스의 openConnection()메소드를 이용한다.    
      
* socket의 이해     
  네트워크상에서 서로 다른 호스트 사이의 통신을 위한 수단.     
  실 전화기를 생각하면 됨.    
  종이컵 부분이 socket임.    
  실은 I/O Stream 임.     
         
* socket의 통신 과정     
  1. Server에서 ServerSocket을 만들고, 클라이언트의 요청을 기다림.  //여기서 생성된 소켓은 클라이언트의 요청을 기다리는 소켓임 통신x.     
  2. Client에서 Socket을 만들고, I/O Stream을 만들어 Server로 요청함.    
  3. Server에서 Client의 요청을 받아 Socket을 만들고, I/O Stream을 만듦. //여기서 만든 소켓은 통신가능.    
  4. 통신    
  5. Socket을 닫음

