*IO란?   
 입력(Input)과 출력(Output)을 뜻한다.     
 입력의 경우 데이터를 읽는다고 생각하면 되고,    
 출력의 경우 데이터를 쓴다고라고 생각하면 된다.   
    
* 단위    
  1. 1byte   
     input system, output system    
     이미지, 동영상등 데이터에 주로 사용     
     2byte보다 훨씬 많이 쓰임    
     
  2. 2byte 단위    
     Readeer, Writer     
     문자열에 주로 사용    
   
* inputstream    
  추상 클래스를 이용해서 객체를 만든다.    
  다른 클래스의 메소드에서 반환(리턴)되는 타입 객체를 얻는다.    
  read()메소드를 이용해서 데이터를 읽으면 된다.    
  read(),read(byte[]) 두 개의 메소드를 이용할 수 있다.   
  read() : 1byte씩 읽는다. 속도가 느리다.    
  read(byte[]) : Byte[] 만큼 읽는다. 속도가 빠르다.    
  사용할때는 반드시 예외처리를 해줘야 한다.   
     
  ``` try {   ```    
  ``` InputStream input변수 = new FileInputStream("파일위치");  ```    
  ``` while (true) { ```    
  ``` int 변수 = input변수.read(); ```   
  ``` System.out.println("데이터 : " + i); ```    
  ``` if(변수 = -1) break; ```     
  ``` } ```    
  ``` } catch (Exception e) { ```    
  ``` System.out.println(e.getMessage()); ```    
  ``` } ```    
  ``` } ```    


