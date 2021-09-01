### 개념
* 서브쿼리 = 가상의 테이블
### 사용 예시
* 주차별 평균
`SELECT daily_stats.week
  , AVG(dialy_stats.incidents_daily)
 FROM (
        SELECT week, date, COUNT(incident_id) AS incidents_daily)
        FROM crimes
        GROUP BY week, date
        ) daily_stats
 GROUP BY daily_stats.week`

* 가장 최근일자와 동일한 날에 발생한 사건들
`SELECT *
 FROM crimes
 WEHRE date = (SELECT MIN(date) FROM crimes)`

### 추가
* 날짜함수, 평균함수 사용시에, 평균은 날짜가 없는 경우도 세기 때문에 조심해야 함
  (e.g. 9/1에 발생한 사건이 없더라도 9/1의 날짜를 셈)
* 서브쿼리 where절에 사용할 경우, 서브쿼리의 결과물은 1개여야 함
* 서브쿼리 where절에서 서브쿼리의 결과물이 N개인 경우, IN / OR 사용



***
강의명 : [백문이불여일타] 데이터 분석을 위한 고급 SQL