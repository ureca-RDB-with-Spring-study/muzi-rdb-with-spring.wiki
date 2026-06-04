# 트랜잭션 격리수준

## 1. READ UNCOMMITED  
커밋되지 않은 데이터 읽음: 트랜잭션 도중 다른 트랜잭션에서 조회한 데이터가  
작업 실패시 롤백되므로 부정확한 읽기가 발생함 (Dirty Read)  
실무에서는 거의 쓰이지 않음.  

## 2. READ COMMITED  
Oracle, PostgreSQL의 기본 설정값으로, 트랜잭션의 내용이 commit 되어야만 다른 트랜잭션이 조회 가능  
READ UNCOMMITED처럼 롤백될 수 있는 데이터 읽기를 방지하여 트랜잭션 중간에 끼어들 경우  
오염된 데이터를 읽지는 않지만, 조회 쿼리를 날릴 때마다 스냅샷을 찍기 때문에  
2번째 쿼리를 날리기 직전 데이터가 변경되면 바뀐 데이터가 보이는 현상이 발생함 (Non-repeatable Read)  

## 3. REPEATABLE READ
Mysql의 기본 설정값으로, 첫번째 SELECT 쿼리에서만 스냅샷을 날리기 때문에 데이터가 수정되거나 삭제되어도  
같은 결과를 출력한다. 하지만 데이터가 삽입된 경우에는 버전을 이용한 스냅샷 매커니즘을 뚫고  
새 데이터가 갑자기 생긴것처럼 보이는 현상이 발생함 (Phantom Read)  
하지만 Mysql은 Gap Lock이라는 기술을 이용해 데이터를 조회하는 도중 다른 트랜잭션에서 해당 데이터에  
새로운 값을 INSERT하는 것을 방지하기 때문에 Phantom Read가 일어나지 않음.  
Serializable과는 달리 단순 조회는 허용하지만 INSERT쿼리만 막아주기 때문에 정합성은 유지하면서  
성능에도 크게 영향을 미치지 않음.  

## 4. Serializable  
트랜잭션이 진행되는 동안 다른 트랜잭션에서의 INSERT와 SELECT를 포함한 데이터 접근을  
아예 막아버리기 때문에 정합성은 무조건 보장되지만 성능이 매우 느려짐.  
정말 중요한 데이터가 아니라면 잘 사용되지 않음.  



# 트랜잭션 - 쿠폰 선착순 발급 동시성 테스트
## 개요
락 전략에 따라 쿠폰 발급의 데이터 정합성과 성능이 어떻게 달라지는지 테스트

## 테스트 환경
선착순 30개 한정 쿠폰, 100명 동시 요청
CountDownLatch로 100개 스레드 동시 출발 구현

## 방식별 정합성 결과
- 락 없음 (문제 버전)  
조회 → 수량 체크 → INSERT를 순차적으로 Java 코드에서 처리.  
수량 체크와 INSERT 사이에 다른 스레드가 끼어들 수 있어 초과 발급 발생.  
```
// 수량 체크 (Java에서)
if (coupon.getIssuedCount() >= coupon.getMaxIssueCount())
    throw new BadRequestException("수량이 소진된 쿠폰");

// ← 이 사이에 다른 스레드가 끼어들면 둘 다 통과
memberCouponRepository.save(memberId, coupon.getCouponId());
couponRepository.increaseIssuedCount(coupon.getCouponId());
```
- Atomic UPDATE  
couponRepository.increaseIssuedCount(coupon.getCouponId()); 대신  
UPDATE coupons SET issued_count = issued_count + 1 WHERE issued_count < max_issue_count  
DB가 체크와 증가를 원자적으로 처리하므로 race condition 없음.  
```
UPDATE coupons
SET issued_count = issued_count + 1
WHERE coupon_id = ?
AND issued_count < max_issue_count
```
- FOR UPDATE (비관적 락)  
SELECT ... FOR UPDATE로 row에 락을 걸어 트랜잭션이 끝날 때까지 다른 트랜잭션 접근 차단.  
완전한 직렬 처리로 정합성 보장.  
```
SELECT * FROM coupons WHERE code = ? FOR UPDATE
```
| 방식 | 평균 수행시간 | 정합성 |
|------|-------------|--------|
| 락 없음 | 912ms | ❌ 초과 발급 |
| Atomic UPDATE | 780ms | ✅ 정확히 30개 |
| FOR UPDATE | 2596ms | ✅ 정확히 30개 |

## 결론
Atomic UPDATE: 정합성과 성능 모두 우수. 단순 카운터 증가에 적합.  
FOR UPDATE: 정합성은 보장되나 직렬화로 인해 약 3배 느림. 복잡한 비즈니스 로직이 필요한 경우 적합.  
락 없음은 트래픽이 몰리는 순간 초과 발급이 발생하므로 사용 금지.  