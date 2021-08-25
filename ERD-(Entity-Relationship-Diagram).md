## ERD의 요소
- ERD = 개체관계도
- Entity : 개체,  테이블
- Attribute : 컬럼 + 데이터 타입
- PK = Primary Key = 식별자
- FK = Foreign Key = 외부식별자
- One to Many, Many to Many
  One쪽은 '|', Many 쪽은 'o'

***

## 데이터 타입
### 숫자
 - 정수 : tinyint(), smallint(), mediumint(), int(), bigint()
 - 실수 : decimal(), double(), float()
### 문자
 - varchar() : 다양한 글자 수
 - char() : 글자수 일정
 - str_to_date 와 같은 함수를 사용해서 string을 date 속성으로 바꾸기도 함
### 날짜
 - date()
 - datetime()
 - timestamp() : datetime() + timezone