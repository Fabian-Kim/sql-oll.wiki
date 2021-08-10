## INSERT
- INSERT INTO {tableName} VALUES {value_list}

### 특정 컬럼에 넣기
- INSERT INTO {tableName}(column_list) VALUES {value_list}
- 괄호 안에 컬럼 이름을 지정하면 됨



## UPDATE
- 기존에 존재하는 데이터를 수정하는 것
- UPDATE 테이블명 SET 컬럼 = 값
- UPDATE 함수에서는 '='을 비교연산자가 아닌 대입연산자로 사용함

### 특정 행의 값을 지정하여 수정하기
- UPDATE 테이블명 SET 컬럼 = 값 WHERE 조건;
- e.g. UPDATE salary SET  salary = salary + 100 WHERE  id=2;



## DELETE
- DELETE FROM 테이블명; -> 전체 데이터 삭제
- DELETE FROM 테이블명 WHERE 조건식; -> 특정 조건에 맞는 행/열만 삭제