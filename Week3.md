## 스칼라 서브쿼리와 인라인 뷰 서브쿼리의 성능 비교

아래는 customer의 id, name과 함께 주문 횟수를 출력하는 sql 테스트 코드이다.
```
package com.study.rdb_study;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.jdbc.core.JdbcTemplate;

@SpringBootTest
public class SubQueryTest {

    @Autowired
    JdbcTemplate jdbcTemplate;

    @Test
    void 서브쿼리_테스트() {
        long start_scalar = System.currentTimeMillis();

        String sql_scalar = """
                SELECT c.customer_id, c.name,
                    (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS order_count
                FROM customers c
                """;

        jdbcTemplate.query(sql_scalar, (rs, rowNum) -> rs.getString("name"));

        long end_scalar = System.currentTimeMillis();
        System.out.println("스칼라 서브쿼리 실행 시간: " + (end_scalar - start_scalar) + "ms");

        long start_inlineView = System.currentTimeMillis();

        String sql_inlineView = """
                SELECT c.customer_id, c.name, COALESCE(t.order_count, 0) AS order_count
                FROM customers c
                LEFT JOIN (
                    SELECT customer_id, COUNT(*) AS order_count
                    FROM orders
                    GROUP BY customer_id
                ) t ON c.customer_id = t.customer_id
                """;

        jdbcTemplate.query(sql_inlineView, (rs, rowNum) -> rs.getString("name"));

        long end_inlineView = System.currentTimeMillis();
        System.out.println("인라인 뷰 실행 시간: " + (end_inlineView - start_inlineView) + "ms");
    }
}
```
``` (customer 5만, order 15만)
스칼라 서브쿼리 실행 시간: 540ms
인라인 뷰 실행 시간: 45ms
```

스칼라 서브쿼리는 customer 1명당 1번씩 서브쿼리로 조회하여 orderid를 비교한다.  
반면 인라인 뷰 서브쿼리는 한 번에 from에서 맨 처음 join할 때 한번에 조회하여 (full scan)  
데이터 양이 많아도 효율적으로 실행할 수 있다.  
  
스칼라는 customer의 양이 많을수록 불리하고, 인라인 뷰는 orders의 양이 많을 수록 불리하다.  
스칼라 서브쿼리는 내부적으로 캐시를 생성하고 서브쿼리에 대한 입출력값을 저장한다.  
때문에 조회할 때마다 데이터가 변동되지 않고 동일하다면 다음 조회에서는 차이가 완만해질 수 있다.  
스칼라는 CPU의 영향을, 인라인 뷰는 메모리/디스크의 영향을 더 받는다.  
위와 같은 다양한 이유로 항상 같은 결과를 볼 수는 없으나, 대체로 인라인 뷰를 사용하는 것이 성능 최적화를 위한 방식으로 채택한다.  

## 추가) 각 서브쿼리는 언제 사용하는가?

헷갈린 부분: 서브쿼리의 종류를 검색하면 select/from/where절 중 어디에 들어가냐에 따라  
스칼라, 인라인 뷰, 중첩 서브쿼리로 분류하기도 하지만, 스칼라 서브쿼리는 **단일값**(1행 1열)을 반환하는 쿼리를 의미하기도 한다.  
즉 인라인 뷰나 중첩 서브쿼리에 스칼라 서브쿼리가 들어갈 수도 있음.  
  
### select절 서브쿼리와 인라인 뷰 서브쿼리  
select절에 서브쿼리가 들어갔다는 것은 원래 데이터 옆에 추가적인 데이터를 덧붙이고 싶다는 의미이다.  
다만 customer 1명당 같은 customerId가 있는 지 검증하기 위해 order테이블은 순회하기 때문에  
2중으로 순회하지 않도록 from절에 미리 join해서 넘겨주는 것이 스칼라 서브쿼리를 인라인뷰 서브쿼리로 대체하는 방식이다.  
정리: 기존 데이터와 함께 집계 데이터 등을 덧붙여 출력할 때 인라인 뷰 서브쿼리를 사용한다.  

### 중첩 서브쿼리
대충 생각했을 때는 언제 중첩서브쿼리를 쓰고 언제 조인을 써야하는지 잘 이해가 되지 않았는데,  
아래와 같이 정리하면 이해하기 쉽다.  
**전제**: 두 테이블과 연관된 데이터를 출력한다.  
ex) 주문 이력이 있는 고객 출력하기 → where o.customer_id = c.customer_id    
  
- 고객 정보만 출력할 때: 중첩 서브쿼리  
```
-- join + join한 테이블 전부 탐색 + 중복제거
select distinct m.member_id, m.name from members m
join orders o on m.member_id=o.member_id
```
```
-- 조건에 맞는 컬럼 발견 시 바로 반환 (exist)
select m.member_id, m.name from members m
where exists (
	select 1 from orders o
    where m.member_id=o.member_id
);
```

- 고객 정보와 주문 정보도 같이 출력해야 할 때: join
```
-- 서브쿼리로 조회 불가능
select m.member_id, m.name, o. order_id from members m
join orders o on m.member_id=o.member_id
```
정리: 다른 테이블에 관련된 조건에 따라 필터링 된 데이터를 출력하고 싶을 때 중첩 서브쿼리를 사용한다.  

### 결론
select절에 서브쿼리를 사용하는 것보다 인라인뷰 또는 중첩 서브쿼리를 사용하는 것이 성능상  
최소한 같거나(단일행 비상관 스칼라 서브쿼리) 더 좋으며,  
참조하는 다른 테이블의 데이터를 덧붙이고 싶다면 인라인뷰 서브쿼리,  
참조하는 다른 테이블과 관련된 조건에 따라 필터링하고 싶다면 중첩 서브쿼리를 사용한다.