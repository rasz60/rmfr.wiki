## JPA

### 1. Application Setting


> application.yml
```
  jpa:
    database-platform: org.hibernate.dialect.MySQL8Dialect
    open-in-view: false
    show-sql: true
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        format_sql: true
        highlight_sql: true
        use_sql_comments: true
```

#### ① database-platform
###### - MySQL 버전에 맞는 hibernate package 작성

#### ② open-in-view
###### - @Transactional 메소드 실행 시, JPA에서 DB Connection을 언제 맺고 끊을지를 설정
###### - true  : Client 단의 응답이 완료된 다음, Connection close
###### - false : 메서드가 종료되면 Connection close

#### ③ show-sql
###### - 실제로 수행되는 쿼리문 콘솔에 보여주기

#### ④ hibernate.ddl-auto
##### ⑴ create 
###### - 엔티티로 등록된 클래스와 매핑되는 테이블을 자동으로 생성
###### - 기존에 해당 클래스와 매핑되는 테이블이 존재한다면 기존 테이블을 삭제(drop)하고 테이블을 생성

##### ⑵ create-drop
###### - create와 동일하게 엔티티 클래스 테이블 생성 후, App이 종료될 때 테이블을 삭제

##### _**⑶ update (*)**_
###### - create와 동일하게 신규 엔티티 클래스 테이블 생성
###### - 자료형이나 속성 변경 값은 감지하지 못함, 엔티티/컬럼 추가 유무만 판단하여 업데이트

##### ⑷ validate
###### - 엔티티 클래스와 테이블이 정상적으로 매핑되는지만 검사
###### - 테이블이 아예 존재하지 않거나, 테이블에 엔티티의 필드에 매핑되는 컬럼이 존재하지 않으면 예외를 발생시키면서 애플리케이션을 종료
###### - 엔티티 클래스의 필드가 매핑되는 테이블에 모두 존재하기만 한다면, 테이블의 컬럼이 더 많더라도 괜찮음

##### ⑸ none
###### - 엔티티 클래스 변화에 대한 아무 반응도 하지 않음


***

> 권장사항 (김영한 JPA 강좌)
```
개발 초기 단계 또는 로컬에서 테스트 : create 또는 update
테스트 서버 : update 또는 validate
스테이징 및 운영 서버 : validate 또는 none
```