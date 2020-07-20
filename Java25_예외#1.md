## 예외   
   
* 예외란?   
  외부환경 요인등에 의해서 문제가 발생할거 같은 곳을 예상하여,    
  문제가 발생하면 이렇게 해라 라고 프로그래밍 해 두는 것.   
  보험이라고 생각하면 편하다.   
    
* 예외처리 문법    
    
  1. try ~ catch   
     ``` try {       ```    
     ```  (문제가 생길수 있는 로직)  ```    
     ```  } catch  (Exception e) {  ```   
     ```  (문제가 발생했을 때 대처방안}  ```   
     ```  }  ```   
     
     finally   
     try ~ catch를 이용할 경우 finally를 사용할 수 있는데,
     finally를 사용하면 try와 catch문의 영향 없이 무조건 실행 된다.   
     
  2. throws    
     예외를 발생시킨 호출 쪽으로 예외를 던져버리는 방식.   
    
  * 예외에 관해서.   
    예외(Exception)의 종류는 아주 많다.   
    모든 예외를 습득할 필요는 없다.    
   
  * 많이 보게되는 예외구문    
    1. ArrayIndexOutOfBoundsException : 배열 사용시 존재하지 않는 index값을 호출하면 발생한다.    
    2. NullPointerException : 존재하지 않는 객체를 가리킬 떄 발생한다.    
    3. NumberFormatException : 문자를 숫자로 처리할때 발생.    
      
  * DB관련 예외구문    
    1. ClassNotFoundException : 드라이브 이름을 찾지 못했을 때.      
    2. SQLException : db url, id, pw가 올바르지 않을 때.     
