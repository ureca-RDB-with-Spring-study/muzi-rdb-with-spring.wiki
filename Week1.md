# 1. 날짜 데이터의 변환
DB에서 join_date, order_time 등의 시간/날짜와 관련된 데이터를 다룰 때 스프링은 이를 어떻게 인식하고 처리할까? 

이 코드는 Entity에 있는 날짜 데이터를 String으로 선언했을 경우 화면에 출력은 가능하지만  
날짜/시간 계신 등의 로직에는 사용할 수 없기 때문에 DateTimeFormmater를 사용하여 직접 가공하는 과정이다.  
이 방법은 매우 raw한 방법이며 비즈니스 로직의 편의성, 타입 안정성, DB와의 호환성 등을 고려하여  
날짜 데이터는 String대신 LocalDateTime으로 사용하는 것을 권장한다.   
```
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class DateUtils {

    public static String formatStringDate(String dateStr, String pattern) {
        DateTimeFormatter inputFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");
        DateTimeFormatter outputFormatter = DateTimeFormatter.ofPattern(pattern);

        LocalDateTime dateTime = LocalDateTime.parse(dateStr, inputFormatter);
        return dateTime.format(outputFormatter);
    }  
}
```


## 년/월/일을 각각 text또는 select-box로 입력받아 String형태로 조립해서 전달하는 방법 
생년월일처럼 시간을 한참 넘겨야 할 수도 있는 상황에서는 이 방법이 주로 쓰인다.  
가령 "2026-05-05"와 같은 패턴으로 전달하기로 했다면 아래와 같이 사용할 수 있다.  

```
import org.springframework.format.annotation.DateTimeFormat;
import java.time.LocalDateTime;

public class UserRequest {
    private String name;

    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private LocalDate birthDate;
    ...
}
```

## datetime-local form 을 사용하는 방법

하지만 호텔이나 병원, 교통 등 서비스 예약의 경우 아래 사진과 같은 달력UI를 많이 사용하는데,  
이는 html에서 `<input type="datetime-local">`을 이용해 데이터를 받아온다.  
<img width="168" height="300" alt="image" src="https://github.com/user-attachments/assets/4441354c-cbb3-4036-ac11-154b630fc8c0" />



만약 2026년 5월 5일 오전 10시 30분을 선택했다고 가정하자.  
이 입력을 받기 위해서는 Controller에서 파라미터를 받을 때 @DateTimeFormat를 사용해야 한다.
```
@PostMapping("/order")
public String save(
    @RequestParam("orderDate") 
    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm") LocalDateTime orderDate) {
    
    System.out.println("주문 날짜: " + orderDate);
    
    return "success";
}
```
또는 DTO객체를 이용한 방식도 있다.
```
import org.springframework.format.annotation.DateTimeFormat;
import java.time.LocalDateTime;

public class OrderRequest {

    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm")
    private LocalDateTime orderDate;
}
```
```
@PostMapping("/order")
public String save(@ModelAttribute EventRequest request) {

    System.out.println("주문 날짜: " + request.getOrderDate());
    orderRepository.save(new Event(request));
    
    return "redirect:/success";
}
```
또한 위의 @DateTimeFormat은 일반Form 또는 URL데이터 (x-www-form-urlencoded)를 받을 때 쓰이며,  
API형태의 서버에서 JSON으로 주고받을 때는 @JsonFormat을 대신 사용한다.
```
@DateTimeFormat(pattern = "yyyy-MM-dd HH:mm:ss") // 폼 데이터용
@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")     // JSON 데이터용
private LocalDateTime orderTime;
```
```
@RestController
public class OrderApiController {

    @PostMapping("/api/orders")
    public ResponseEntity<OrderResponse> createOrder(@RequestBody OrderRequestDto dto) {
        System.out.println("주문 시간: " + dto.getOrderTime());
        
        return ResponseEntity.ok(new OrderResponse("상품A", LocalDateTime.now()));
    }
}
```

이 동작 과정을 살펴보자면, JSON규격 자체에는 날짜 타입이 없기 때문에 입력값이 문자열로 들어온다.
```
{
  "orderId": 101,
  "orderTime": "2026-05-05 22:10:00"
}
```
Jackson라이브러리가 @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")패턴에 설정된 규칙을 읽은 후,  
들어온 데이터 "2026-05-05 22:10:00"를 규칙에 맞춰 파싱한다. (yyyy: 2026, MM: 05 ...)
이 쪼개진 숫자들을 가지고 LocalDateTime.of(2026, 5, 5, 22, 10, 0) 메서드를 호출하여 메모리에 날짜 객체를 생성하고 DTO에 할당한다.
응답의 경우 역시 @JsonFormat패턴에 따라 LocalDateTime값을 문자로 변환하여 JSON을 전달한다.

만약 패턴은 yyyy-MM-dd인데 2026/05/05또는 2026-02-30과 같이 잘못된 패턴이나 날짜가 입력되면 InvalidDefinitionException과 같은 예외를 발생시킨다.



```
<input type="datetime-local" id="myDate">
<button onclick="console.log(document.getElementById('myDate').value)">값 확인</button>
```
<img width="399" height="323" alt="image" src="https://github.com/user-attachments/assets/afd06b36-ae20-4f80-92ba-8d9752e8f058" />
<img width="570" height="211" alt="image" src="https://github.com/user-attachments/assets/eeeb8256-b9d3-4282-b0c0-81731cd0a8e6" />

```
(검증)
### 주문(Order) 생성 테스트
POST http://localhost:8080/orders
Content-Type: application/json

{
  "customerId": 55,
  "orderDate": "2026-05-06T15:00",
  "status": "PENDING",
  "orderItems": [
    {
      "productId": 1,
      "quantity": 2
    },
    {
      "productId": 2,
      "quantity": 1
    }
  ]
}

### 주문 응답 테스트
GET http://localhost:8080/orders/1

(결과)
{
  "orderId": 1,
  "customerId": 1,
  "orderDate": "2026-05-06T15:00:00",
  "status": "PENDING"
}
Response file saved.
> 2026-05-06T003939.200.json

Response code: 200; Time: 10ms (10 ms); Content length: 81 bytes (81 B)
```
  


# 2. Concat과 데이터의 오염

우리는 문자열을 합쳐서 출력할 때 concat() 함수를 자주 사용하곤 하는데, concat()안에 null이 들어가면 어떻게 될까?  
sql에서 null은 '알 수 없음'으로, null이 하나라도 들어가면 결과값 역시 '알 수 없음'으로 판단하여 null을 반환한다.  
```
select concat(name, ': ', description) from products;
```

<img width="341" height="87" alt="image" src="https://github.com/user-attachments/assets/702eb549-d1a6-4ae2-bcbc-7cfad9a191e1" />
<img width="205" height="90" alt="image" src="https://github.com/user-attachments/assets/d9cd42b8-00ce-418a-9426-d732bd30d19c" />


해결책으로 concat_ws를 사용할 수 있다.  
ws는 With Separator의 약자로, 첫 번째 인자로 구분자를 받는다.
```
SELECT CONCAT_WS('.', 'HELLO', 'WORLD', 'GOOD');
결괏값: HELLO.WORLD.GOOD

SELECT CONCAT_WS('', 'HELLO', 'WORLD', 'GOOD');
결괏값: HELLOWORLDGOOD

SELECT CONCAT_WS(' ', 'HELLO', 'WORLD', 'GOOD');
결괏값: HELLO WORLD GOOD
```  
CONCAT 함수에는 NULL 값이 하나라도 포함되어 있으면 NULL이 반환되는 반면, CONCAT_WS 함수에는 NULL 값이 있어도 이를 무시하고 문자열을 연결한다.
```
select concat_ws(' ', name, description) from products;
```
<img width="213" height="101" alt="image" src="https://github.com/user-attachments/assets/3efabaec-24a6-45e6-a0f1-739235a49909" />


