스칼라 서브쿼리와 인라인 뷰 서브쿼리의 성능 비교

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
