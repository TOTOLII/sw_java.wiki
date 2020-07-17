## API    
* Random    
  랜덤 숫자를 구할 때 사용한다.   
  예전에는 Math.random()이 많이 사용 되었다.    
  객체를 생성해 지정 시켜줘야 한다.    
  Random a = new Random(); 으로 사용 된다.     
    
* Math.random()    
  double 타입의 수를 발생시킨다.    
  static이기 때문에 객체를 생성하지 않고 사용 가능하다.     
    
* Scanner    
  키보드에서 타이핑 하는 문자열 또는     
  입출력 프로그래밍에서 문자열을 읽어올 때 사용     
     
  예) Scanner a = new Scanner(System.in);    
      int i = a.nextInt();     
      System.out.println("i = " + i);    
    
* next와 nextline의 차이점    
  next와 nextline 둘다 문자열을 입력을 받는 기능이 있지만,   
  nextline 의 경우 처음 개행문자(줄바꿈)을 만나면   
  개행문자 까지만 입력을 받고, 나머지는 버린다.    
  조심해서 사용 해야 한다.   

* system.out.println(sysout)     
  실제 개발 산출물에는 나타나지 않고, 콘솔 창에만 표시가 된다.   
  테스트용으로 많이 사용 된다.    
  pirnt와 println의 차이점을 알아 두어야 한다.    
     
* print과 println의 차이점    
  println은 개행(줄바꿈)을 해준다.    
