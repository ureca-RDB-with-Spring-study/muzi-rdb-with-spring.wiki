# JOIN과 N+1 Problem
데이터를 구성할 때 엔티티 간 연관관계를 맺게 되는데, 
이 연관 데이터를 어떻게 가져오느냐에 따라 성능이 크게 달라진다.  
그 중 가장 흔하게 마주치는 문제가 바로 N+1이다.
 
## 1. N+1이란?  
한 줄로 정의하면 다음과 같다.  

이론상 1번의 SQL로 끝낼 수 있는 작업을, 실제로는 1 + N번의 SQL로 처리하게 되는 코드 패턴  


1: 메인(부모) 데이터를 가져오는 쿼리  
N: 가져온 부모 각각에 대해 자식 데이터를 또 가져오는 쿼리  

부모를 10건 가져오면 자식 조회만 10번 더 → 총 11번의 SQL이 DB로 나간다.  
핵심은 "한 방에 가능한 일을 비효율적으로 짜서 N+1번이 된다"는 점이다.  

## 2. 문제인식
```
public class OrderDetailResponse {
    private Long orderId;
    private Long customerId;
    private LocalDateTime orderDate;
    private String status;
    private List<OrderItemResponse> orderItems;
    private int totalPrice;
}
```
```
public class OrderItemResponse {
    private String productName;
    private int price;
    private int quantity;
    private int totalPrice;
}
```
OrderDetailResponse는 주문상세 화면이다. 주문한 날짜와 배송 상태, 총 가격, 어떤 상품을 주문했는지 나온다.  
여기서 눈여겨 볼 것은 **List\<OrderItemResponse\> orderItems**이다.  
OrderItem테이블이 없으면 Order테이블의 주문 상품 컬럼에 상품을 1개밖에 등록하지 못하거나,  
"컴퓨터, 마우스, 키보드"처럼 여러 상품을 1개의 컬럼에 넣어야 하는데 이는 제1정규형을 위반한다.  
(제1 정규형: 하나의 컬럼에는 하나의 값만 들어가야 한다)

이 때문에 테이블 Order, OrderItem이 분리되어 1:N관계를 맺고 있는데,  
아래처럼 하나의 주문(Order)을 주문정보를 조회할 때 주문한 아이템을 전부 조회하는 로직이 수행된다.  
``` 
    List<Order> orders = orderRepository.findByCustomerId(customerId);   → SELECT * FROM orders WHERE customer_id = 1;

    return orders.stream()
            .map(order -> {
                // N개의 각 주문마다 order_items필드 채워주기
                List<OrderItemResponse> items = 
                    orderItemRepository.findOrderItemsByOrderId(order.getOrderId());   → SELECT * FROM order_items WHERE order_id = N;
                
                return OrderResponse.toDto(order, items); 
            })
            .collect(Collectors.toList());
```

## 3. 해결방법
### JOIN
가장 간단한 방법은 JOIN을 통해 한 번의 쿼리만 실행하는 것으로 알려져 있다.
위의 코드에서는 findOrder/findOrderItem 2개의 로직을 수행했지만  
repository에 findOrderWithItem이라는 별도의 메서드를 만든다.  
```
String sql = """ 
select o.order_id, o.customer_id, o.order_date, o.status, p.name, p.price, oi.quantity 
from orders o left join order_items oi on o.order_id = oi.order_id 
left join products p on oi.product_id = p.product_id 
where o.customer_id = ? 
order by o.order_id 
""";
```
하지만 이 방법을 사용할 경우 N:1관계에서는 괜찮지만 1:N관계에서는 치명적인 문제가 발생한다.  
부모가 N일 경우에는 select했을 때 N개의 컬럼만 반환되지만, 부모가 1일 경우 자식의 개수만큼 결과가 반환된다.  
위의 예시에서도 order_id=1 / order_item=1, order_id=1 / order_item=2, order_id=2 / order_item=1, ...와 같이  
하나의 order가 order_item의 개수만큼 반복되어 나온다.  
또한 실무에서는 10개씩 나눠서 보기와 같은 페이징 기능이 요구되는데, join 후 페이징을 하면  
order가 아닌 order_item을 기준으로 수행하기 때문에 원하지 않는 결과가 나올 수 있다.  
### IN
findOrderItemsByOrderId()를 가지고 OrderItem을 하나씩 가져와서 List에 넣는 대신,  
IN연산자를 사용해 쿼리 한 번에 List<OrderItem>을 반환한 후 메모리에서 합치는 방식을 사용한다. 
```
public List<OrderItem> findInOrderIds(List<Long> orderIds) {
    if (orderIds.isEmpty()) return Collections.emptyList();

    // 주문 ID 개수만큼 ?,?,? 를 생성 (예: order_id IN (?, ?, ?))
    String inSql = String.join(",", Collections.nCopies(orderIds.size(), "?"));
    String sql = String.format("SELECT item_id, order_id, product_name, price FROM order_items WHERE order_id IN (%s)", inSql);

    return jdbcTemplate.query(sql, orderIds.toArray(), orderItemRowMapper);
}
```
Collections.nCopies(orderIds.size(), "?")은 orderId의 개수만큼 "?"를 원소로 가지는 컬렉션을 만들고,  
이를 String.join을 이용해 ","를 구분자로 합쳐 inSql에 저장한다. orderIds.size()가 3이라면 "?, ?, ?"이 된다.  
이 방법을 이용해 얻어낸 Id의 리스트를 가지고 Map<Long, List<OrderItem>>형태로 그룹화한 뒤 dto로 변환한다.
```
public List<OrderResponse> getOrdersByCustomer(Long customerId) {
    // 1. 주문 목록 조회 (쿼리 1번)
    List<Order> orders = orderRepository.findByCustomerId(customerId);
    if (orders.isEmpty()) return Collections.emptyList();

    // 2. 주문 ID들만 추출
    List<Long> orderIds = orders.stream()
            .map(Order::getOrderId)
            .collect(Collectors.toList());

    // 3. 해당 주문들에 속한 모든 아이템 한 번에 조회 (쿼리 1번)
    List<OrderItem> allItems = orderItemRepository.findInOrderIds(orderIds);

    // 4. 아이템들을 orderId를 기준으로 그룹화 (Map<Long, List<OrderItem>>)
    Map<Long, List<OrderItem>> itemsByOrderId = allItems.stream()
            .collect(Collectors.groupingBy(OrderItem::getOrderId));

    // 5. 메모리 내에서 주문과 아이템 매칭하여 DTO 변환
    return orders.stream()
            .map(order -> {
                List<OrderItem> items = itemsByOrderId.getOrDefault(order.getOrderId(), Collections.emptyList());
                // OrderItem -> OrderItemResponse 변환 로직 포함
                return OrderResponse.toDto(order, items); 
            })
            .collect(Collectors.toList());
}
```
참고: 위의 findInOrderIds()는 NamedParameterJdbcTemplate를 사용하면 조금 더 간단히 구현할 수 있다.
```
public List<OrderItem> findInOrderIds(List<Long> orderIds) {
    String sql = "SELECT * FROM order_items WHERE order_id IN (:orderIds)";
    Map<String, Object> params = Map.of("orderIds", orderIds);
    
    return namedParameterJdbcTemplate.query(sql, params, orderItemRowMapper);
}
```
## 4. insert/update에서의 N+1
N+1문제는 사실 조회할 때 쿼리가 N번 더 나가는 현상을 뜻하지만,  
삽입이나 수정과 같은 쓰기 작업에서도 같은 원리로 비효율이 발생한다.  
주문을 완료했을 때 Order테이블에 주문번호, 이름과 주소, 총 금액 등이 포함된 정보가 저장되어야 한다.  
동시에 order_item테이블에 각 주문 당 어떤 아이템이 주문되었는지 저장도 해야하고, products테이블에서 재고 차감도 해주어야 한다.  
```
// 주문 저장 (1번)
Order order = orderRepository.save(orderCreateRequest.toEntity());

// 주문 아이템 저장 + 재고 차감 (아이템 개수만큼 N번)
for (CartItem cartItem : cartItems) {
    orderItemRepository.save(item);
    productRepository.decreaseStock(cartItem.getProductId(), cartItem.getQuantity());
}
```
이 때는 Id를 추출하고 다행히 데이터를 그룹화하는 과정을 직접 구현할 필요 없이 jdbcTemplate.batchUpdate를 사용하여 해결이 가능하다.  
```
public OrderItem save(OrderItem orderItem) {    // 수정 전
    String sql = "insert into order_items (order_id, product_id, quantity) values (?, ?, ?)";
    jdbcTemplate.update(sql, orderItem.getOrderId(), orderItem.getProductId(), orderItem.getQuantity());

    return orderItem;
}
```
```
public void saveAll(List<OrderItem> items) {    // 수정 후
    String sql = "INSERT INTO order_items (order_id, product_id, quantity, price) VALUES (?, ?, ?, ?)";
    
    jdbcTemplate.batchUpdate(sql, new BatchPreparedStatementSetter() {
        @Override
        public void setValues(PreparedStatement ps, int i) throws SQLException {
            OrderItem item = items.get(i);
            ps.setLong(1, item.getOrderId());
            ps.setLong(2, item.getProductId());
            ps.setInt(3, item.getQuantity());
            ps.setInt(4, item.getPrice());
        }

        @Override
        public int getBatchSize() {
            return items.size();
        }
    });
}
```
```
public void decreaseStocks(List<CartItem> cartItems) {     // 재고 차감 로직도 마찬가지로 수정
    String sql = "UPDATE products SET stock = stock - ? WHERE product_id = ?";

    jdbcTemplate.batchUpdate(sql, new BatchPreparedStatementSetter() {
        @Override
        public void setValues(PreparedStatement ps, int i) throws SQLException {
            CartItem item = cartItems.get(i);
            ps.setInt(1, item.getQuantity());
            ps.setLong(2, item.getProductId());
        }

        @Override
        public int getBatchSize() {
            return cartItems.size();
        }
    });
}
```
BatchPreparedStatementSetter 인터페이스에 있는 setValues()와 getBatchSize()를 구현햐여 batchUpdate에 넘겨주면 BatchSize단위로 쿼리를 실행할 수 있다.   
사이즈가 너무 크면 메모리 부족/트랜잭션 락 시간 증가 등의 문제가 발생하므로 적절한 사이즈를 사용해야 한다.  
역시 NamedParameterJdbcTemplate를 사용하면 조금 더 간단하게 구현할 수 있다.
```
public void saveAll(List<OrderItem> items) {
    // 필드명과 쿼리의 :이름이 같으면 자동으로 매핑된다
    String sql = "INSERT INTO order_items (order_id, product_id) VALUES (:orderId, :productId)";

    SqlParameterSource[] batch = SqlParameterSourceUtils.createBatch(items);
    namedParameterJdbcTemplate.batchUpdate(sql, batch);
}
```

_이 내용은 나중에 JPA에서도 Fetch Join과 @BatchSize로 이어진다._
