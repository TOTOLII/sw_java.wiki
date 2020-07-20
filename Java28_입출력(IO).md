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
  사용할때는 반드시 아래와 같이 예외처리를 해줘야 한다.   
     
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
     
* OutputStream    
  Inputstream과 똑같이 추상 클래스이다.    
  클래스를 이용해서 객체를 만든다.    
  혹은 다른 클래스의 메소드에서 반환(리턴)되는 타입 객체를 얻는다.    
  write()메소드를 이용해서 데이터를 읽으면 된다.    
  write(), write(byte[]), write(byte[], int, int) 세개의 메소드를 이용할 수 있다.   
  write(byte[], int, int)는 데이터를 원하는 위치에서 원하는 숫자만큼 쓸 수 있다.     
  예) write(byte[5], 0, 2])로 사용하면, 5칸씩 데이터가 들어가는 형식에서 0,1,2칸 까지 밖에 데이터가 들어가지 않음.   
   
  OutputStream 구문도 아래와 같이 예외처리는 필수이다.    
     
  ``` try { ```     
  ``` OutputStream os(변수명) = new FileOutputStream("파일위치"); // 파일이 없으면 생성하고, 같은 이름이 있다면 덮어쓴다.```    
  ``` String str(변수명) = "오늘 날씨는 아주 좋습니다." ;  ```   
  ``` byte[] bs(변수명) = str(변수명).getBytes(); //getbyte로 문자열 하나 하나를 바이트로 변경한다.```    
  ``` os(변수명).write(bs);```    
  ``` } catch (Exception e) { ```    
  ``` } ```    
      
* 주의점    
  반드시 예외처리를 해야한다. IOException이다.    
  마지막은 close()로 외부연결을 끝내야 한다.    
  close로 외부연결을 끊지 않으면 계속 연결되어있는 상태라 주의가 필요하다.    
  
* DataInpuStream, DataOutputStream     
  byte단위로 문자열을 처리하는 InputStream, OutputStream 보다 편리하게 고안된 클래스이다.    
  아래와 같이 사용한다.     
   
  ``` InputStream is = null; ```    
  ``` Datainputstream dis = null; ```    
  ``` Outputstream os = null; ```    
  ``` DataOutputStream dos = null;  ```    
  ``` try { ```     
  ``` is = new FileinputStream("파일위치"); ```     
  ``` dis = new DataInputStream(is); ```     
  ``` String str = dis.readUTF(); ```     
  ``` os = new FileoutputStream("파일위치"); ```     
  ``` dos = new Dataoutputstream(os); ```    
  