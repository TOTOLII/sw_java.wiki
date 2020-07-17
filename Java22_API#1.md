## API
   
* API란?   
  편리한 기능을 이용할 수 있게 정의해둔 클래스들을    
  API(Applocation Programming Iterface) 라고 한다.   
  누군가가 만들어 놓은 기능들이라고 생각하면 된다.   
    
* 저수준 언어   
  인간이 쉽게 이해하기 어려운 언어   
  현재는 시스템 또는 하드웨어 개발자 들이 많이 사용한다.   
   
* 고수준 언어   
  인간이 이해하기 쉬운 언어   
   
## String    
    
* String이란?   
  객체형 자료이다.    
  객체형 자료의 경우 new 연산자를 사용하여 값을 할당해 주는 문법을 사용해야 하지만   
  Aclass aclass = new Aclass; 가 기본 문법이지만    
  String의 경우 편하게 사용하라고 new 연산자를 사용하지 않고    
  String a = "hewllow" 로 사용 가능.    
  String a = new a("hellow") 로도 사용 가능.   
   
* String의 주요 기능들   
  1.concat : 문자열 연결    
    system.out.println(str1.concat(str2));   
    
  2. substring : 문자열 자르기    
     system.out.prontln(str1.substring(3));   
    
  3. length : 문자열의 길이    
     system.out.prontln(str1.length());    
     
  4. toUpperCase : 대문자로 만들기   
     system.out.prontln(str1.toUpperCase());    
    
  5. toLowerCase : 소문자로 만들기   
     system.out.prontln(str1.toLowerCase());   
    
  6. charAt : 특정위치의 글자 찾기   
     system.out.prontln(str1.charAt(3));
    
  7. indexOf : 특정문자열의 위치    
     system.out.prontln(str1.indexOf('c'));

  8. equals : 문자열 비교   
     system.out.prontln(str1.equals(str4));   
    
  9. trim : 문자열 공백 제거   
     **주의 : 문자열과 문자열 사이의 간격은 유지됨.**    
     system.out.prontln(str5.trim());    
    
  10. replace : 특정 문자 변경   
      system.out.prontln(str1.replace('a', 'Z'));    
    
  11. replaceAll : 특정 문자열 변경     
      system.out.prontln(str1.replaceAll(3));    

* String의 단점    
  String객체의 경우 처음 초기화된 데이터에    
  변화가 생기면 기존 것을 재활용 하기 보다는 새것을 찾는다.   
  이러한 이유로 메모리가 과소비 된다.   
   
  예를 들어 str1이라는 변수에 abc를 할당했을 때,   
  str1+"DEF"를 실행하게 되면,   
  기존에 있던 변수 데이터에 DEF를 추가하는 것이 아닌,   
  새로운 변수 데이터를 생성한다.    
  즉, 메모리가 중복된다.    
    
  이러한 이유로 String 대안으로 StringBuffe와 StringBuilder가 등장했다.    
     
## StringBuffer와 StringBuilder     
    
* 차이점    
  String Buffer, StringBuilder  다른 기능들은 동일 하지만,    
  StringBuilder가 속도 면에서 조금 빠르다.   
   
* 주요기능    
  1. Append : 문자열 추가    
     a.append("fdad");    
  
  2. insert : 특정 위치에 문자열 추가    
     a.insert(3, "aaaa");    
   
  3. delete : 문자열 삭제     
     a.delete(3,5);     
     
  4. deleteCharAt : 특정 문자 하나 삭제    
     a.deletecharAt(10);    

  