* map 계열 컬렉션 클래스    
    
* HashMap
  물품 보관함을 이용하려면 각각의 번호에 해당하는 키가 필요하다.    
  이를 비슷한게 map이다.    
  키만 유니크(중복 x)이고 데이터는 중복 되어도 괜찮다.    
  ```HashMap<Integer, String> 변수명 = new HashMap<Integer, String>();```
     키의 값이 Integer, 데이터의 값이 String이다.     
  ```변수명.put(0, "데이터 값"); 으로 데이터를 삽입```    
  ```변수명.get(인덱스 값); 으로 해당하는 인덱스의 데이터를 가지고 옴.```    
  ```변수명.remove(인덱스 값); 으로 해당하는 인덱스의 데이터를 삭제.```    
  ```변수명.clear();를 사용하여 모든 값을 삭제.```    
  ```Interator<Integer> 변수명 = hashmap변수명.Keyset().iterator();```    
     **Keyset(인덱스 값) 빈칸이면 모두 얻어옴.**     
     ** iterator : 인덱스에 순차적으로 갈수 있는 반복자를 구해주세요.**     
  ``` while (변수명.hasNext()) { //다음이 있으면 밑에 부분 실행```    
  ``` String 변수명 = map변수명.get(iterator.next()); 데이터 값을 가져옴. ```       
     
* HashSet    
  Set계열 자료구조에서는 데이터의 순서는 없다.    
  하지만 중복된 데이터는 허락하지 않는다.    
  지울때 remove를 사용하여 삭제할 경우,     
  선택한 값과 저장된 데이터의 위치가 달라 삭제가 되지 않는다.   
  따라서 hashcode를 오버라이드 해서 삭제를 해야 한다.    
  자세한 내용은 이클립스 코드 참조.    
     
* Hashcode    
  해당 객체의 주소값을 정수로 뽑아준다.        
     
* HashSet의 데이터 삭제방법    
  ``` @override  //들어오는 값과 가지고 오는 값이 같은 것인가 비교```    
  ``` public boolean equals(Objet obj) {```     
  ``` String compareValue = obj.toString();```    
  ``` String thisValue = toString(); ```    
  ``` return thisValue.equals.equals(compareValue);```   
     
  ``` @override // 맞다면 삭제```    
  ``` public int hashCode() { ```    
  ``` return toString().hashcode(); ```     
    
* Iterator    
  반복자라는 의미이다.    
  데이터를 반복적으로 검색하는데 아주 유용하다.     
     
  배열이 하나일 경우     
  ``` Iterator<string> 변수명 = 배열변수명.iterator(); 로 사용한다. ```    
     
  hashMap같이 키 값과 데이터 값이 둘다 있을 때에는     
  ``` Set<Integer> set변수명 = hasMap 변수명.Keyset();```    
  ``` Iterator<Integer> iterator변수명 = set변수명.iterator();```     
  ``` while (iterator변수명.hasNext()) {```    
  ``` Integer key변수명 = iterator변수명.next();```    
  ``` System.out.println(key변수명 + " : " + hashmap변수명.get(key변수명)); ```    
  위와 같이 사용한다.   