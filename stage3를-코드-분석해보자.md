### Scanner
키보드로 입력받기 위해 Scanner 라는 클래스

* 문자 또는 엔터를 치기 전까지의 문장 전체를 입력

```java
//this.scanner = new Scanner(System.in);
scanner.nextLine();>> 한 줄 단위로 입력을 받기 때문에 개행문자(Enter)도 포함한다. 
scanner.next();>> 공백을 기준으로 한 단어 또는 한 문자씩 입력받는다.
scanner.nextInt();>> 정수를 받아준다.
```
- 장점::
1-1. Scanner 의 입력 메소드들은 대부분 공백과 개행(' ', '\t', '\r', '\n' 등등..)을 기준으로 읽는다. 이 덕분에 사용자의 편의에 따라 쉽게 입력을 받을 수 있다.

++  BufferedReader

 scanner의 next()등의 메서드 내에서 여러가지 정규식을 검증하기 때문에 실행 속도가 느리다.
 1. 정규식을 검증하지도 않고,
 2. 문자를 입력받아 버퍼에서 한꺼번에 전송하기 때문에 실행속도가 매우 빠르다. 

```java
//입력
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
String s = br.readLine//readLine은 반환값을 String으로 넘기기 때문에, 다른 타입으로 사용하고 싶을 때에는 형변환필요
/* split을 이용한 Parsing */
String[] stringArray = s.split(" "); //띄어쓰기를 구분자로 파싱한다.

/* StringTokenizer을 이용한 Parsing */
StringTokenizer st = new StringTokenizer(s, " ");
while (st.hasMoreTokens()) { 
	System.out.println(st.nextToken()); 
}
```
```java
//출력
BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));

String s = "abcdef";
bw.write(s + "\n"); //s에 있는 값을 모두 출력, 개행이 필요할 경우 \n을 사용

bw.flush(); //버퍼에 있는 값을 모두 출력시킴
```

### StirngBuffer & StringBuilder

차이점 :: 동기화 처리에 관한 차이 

로직에 대해 멀티스레드와 단일 스레드가 있는데 

StringBuffer 클래스는 내부적으로 버퍼라고 하는 독립적인 공간을 가지게 된다. 멀티스래드에서 독립적으로 사용되어 안전하다. 

멀티스레드에서 사용의 단점은 여러스레드가 동시에 접근할때 수행에 문제가 생기는 경우가 있다. 그때 synchronized(먼저 들어온 쓰레드가 종료될 때까지 기다리게 된다.)예약어를 같이 사용하여 문제를 해결할 수 있다. 

StringBuilder는 독립적으로 사용이 안되어 안전하지 못하지만 StringBuffer보다 성능이 빠르다. 

```java
private StringBuffer appendTabs () {
		//
		StringBuffer buffer = new StringBuffer(); 
		
		for (int i=0; i<this.position.tabCount(); i++) {
			buffer.append("\t"); 
		}
		
		return buffer; 
	}

...

@Override
	public String toString() {
		// 
		StringBuilder builder = new StringBuilder(); 
		
		builder.append("name:").append(name); 
		builder.append(", email:").append(email); 
		builder.append(", nickname:").append(nickname); 
		builder.append(", phone number:").append(phoneNumber); 
		builder.append(", birthDay:").append(birthDay); 
		builder.append(", role:").append(role); 
		
		return builder.toString(); 
	}
```

### 'Entity' vs 'DTO' vs 'VO'


stage 3의 샘플코드를 보면서 Entity와 Dto와 추가적으로 Vo간의 특징과 차이점을 찾아보았다.

``` Java
package javastory.club.stage3.step4.service;
package javastory.club.stage3.step4.service.dto;

public class MemberDto {
	private String email;
	private String name;
	private String nickName;
	private String phoneNumber;
	private String birthDay;
}
...

package javastory.club.stage3.step1.entity.club;

public class CommunityMember implements Entity {
	private String email;
	private String name;
	private String nickName;
	private String phoneNumber;
	private String birthDay;
}
```
VO: 값 자체를 표현하는 객체(불변객체),setter 메서드는 가지지 않는다.
생성자를 통해서만 값을 초기화 해야한다.
이외의 로직을 포함할 수 있다. 

DTO : 데이터 전달용 객체이다. getter와 setter를 갖는다.
getter setter로직만 가지고 있는것을 권장한다. 

Entity클래스 : 데이터 베이스와 매핑되어있는 클래스이다. 
id로 구분된다. 
로직을 포함한다. 
(요청이나 응답값으로 사용하면 안된다.) 


### String 클래스 
inputStr.trim();


### stream
배열 또는 컬렉션 인스턴스에 함수 여러 개를 조합해서 원하는 결과를 필터링하고 가공된 결과를 얻을 수 있다.
1-1.배열스트림

```java
String[] arr = new String[]{"a", "b", "c"};
Stream<String> stream = Arrays.stream(arr);
Stream<String> streamOfArrayPart = 
  Arrays.stream(arr, 1, 3); // 1~2 요소 [b, c]
```

### Arrays.copyOfRange
배열을 
```java
private TravelClub[] clubs;
private int index;
...
this.clubs = new TravelClub[10];//초기화 하고 
this.index= 0;
...
public void register(TrableClub travelclub){
clubs[index]= travelclub;
index ++;
}
...
배열의 내용을 볼떄 원하는 길이의 배열을 보고 싶을떄 for문을 이용하지 않고 
배열의 원본을 복사해서 보게한다. 
...
return Attays.copuOfRange(clubs,0,index); // 0번 부터 index까지 
```

### Optional 
 NPE(NullPointerException)을 방지 하기 위해 만들어짐 npe의 예외처리를 해줌
- Optional은 Wrapper 클래스이기 때문에 값이 없을 수도 있는데, 이때는 Optional.empty()로 생성할 수 있다.
```java
Optional<String> optional = Optional.empty();
System.out.println(optional); // Optional.empty
System.out.println(optional.isPresent()); // false
// 사용법 
/01.  Optional.of() - 값이 Null이 아닌 경우
// Optional의 value는 절대 null이 아니다. null이 아니라면 Optional.of()로 생성할 수 있다. 만약 Optional.of()로 Null을 저장하려고 하면 NullPointerException이 발생한다.
Optional<String> optional = Optional.of("MyName");

//02. Optional.ofNullbale() - 값이 Null일수도, 아닐수도 있는 경우
// Optional의 value는 값이 있을 수도 있고 null 일 수도 있다.
Optional<String> optional = Optional.ofNullable(getName());
String name = optional.orElse("anonymous"); // 값이 없다면 "anonymous" 를 리턴
또는 orElseGet 메소드를 이용해서 값이 없는 경우라도 안전하게 값을 가져올 수 있다.
List<String> nameList = Optional.ofNullable(getNames())
    .orElseGet(() -> new ArrayList<>());

```

++  isPresent() 메소드
- Boolean 타입
- Optional 객체가 값을 가지고 있다면 true, 값이 없다면 false 리턴
```java
Optional.ofNullable(clubStore.retrieveByName(clubDto.getName()))
				.ifPresent(dto -> {
					throw new ClubDuplicationException("Club already exists with name:" + clubDto.getName());
				});

//Optional.ifPresent()는 dto가 있을 경우 실행할 람다를 인자로 받는다. 
```
[Optional 더알아보기 ](https://www.latera.kr/blog/2019-07-02-effective-optional/)