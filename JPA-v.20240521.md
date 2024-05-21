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

> hibernate.ddl-auto 권장 사항 (김영한 JPA 강좌)
```
개발 초기 단계 또는 로컬에서 테스트 : create 또는 update
테스트 서버 : update 또는 validate
스테이징 및 운영 서버 : validate 또는 none
```

#### ⑤ properties.hibernate
##### ⑴ format_sql : 콘솔 로그에 포맷팅 된 sql문으로 입력
##### ⑵ highlight_sql : ANSI 문 식별하여 색깔 처리
##### ⑶ use_sql_comments : SQL 내부에 /* */의 주석을 추가

***

### 2. Entity Setting
##### - com.project.rmfr.entity package에 생성
##### - @Entity, @Table(name="실제 테이블명"), @Getter, @Setter 어노테이션 주입
```
@Entity
@Table(name = "allNoticeContents")
@Getter
@Setter
public class AllNoticeContents {
```


##### - Id 변수 하나 이상 필수, @Id or @EmbeddedId 어노테이션 주입 (-> 해당 변수는 PK가 됨)
```
    // Id 사용
    @Id
    @GeneratedValue(generator="uuid2") // uuid 형식의 Id 자동 생성
    @GenericGenerator(name="uuid2", strategy = "uuid2") // uuid 형식의 Id 자동 생성
    @Column(columnDefinition = "VARCHAR(100)")// auto-generator를 사용하면 int, float 자료형만 사용 가능, uuid 형식은 binary(16) 사용해야함.
    private String ancUuid;

    // EmbeddedId 사용
    @EmbeddedId
    private ContentHitsCK contentHitsCK;
```

> ※ EmbeddedId 
##### - ID 컬럼이 하나 이상일 때 혹은 다양한 엔티티에 같은 컬럼을 Id로 쓰는 경우
##### - @Embeddable 어노테이션 클래스 생성 후, Id로 쓰일 키 값을 정의
##### - entity 클래스에서 해당 클래스의 객체로 @EmbeddedId 어노테이션 사용한 변수 정의

```
@Embeddable
@Data
public class ContentHitsCK implements Serializable {

    @ManyToOne(fetch= FetchType.LAZY)
    @JoinColumn(referencedColumnName = "anbUuid", name="anbUuid")
    private AllNoticeBoard anbUuid;

    @ManyToOne(fetch= FetchType.LAZY)
    @JoinColumn(referencedColumnName = "ancUuid", name="ancUuid")
    private AllNoticeContents ancUuid;

    @ManyToOne(fetch= FetchType.LAZY)
    @JoinColumn(referencedColumnName = "mId", name="ancHitsId")
    private Members ancHitsId;
}


@Entity
@Table(name="ContentHits")
@Getter
public class ContentHits {

    @EmbeddedId
    private ContentHitsCK contentHitsCK;

    @Column(columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP", nullable = false)
    private LocalDateTime ancHitsDate;
}
```

##### - Column 정의 방법
```
    /*
     * columnDefinition = 자료형, 길이, Default 등 설정
     * nullable = null 허용 유무 설정
     * 각 RDBMS 자료형과 매칭되는 JAVA 자료형으로 변수 선언
     *
     */

    @Column(columnDefinition = "VARCHAR(1000)", nullable = false)
    private String ancTitle;

    @Column(columnDefinition = "LONGTEXT", nullable=false)
    private Clob ancContents;

    @Column(columnDefinition = "VARCHAR(300)")
    private String ancKw;

    @Column(columnDefinition = "TIMESTAMP DEFAULT CURRENT_TIMESTAMP", nullable = false)
    private LocalDateTime ancRegDate;
```

##### - foriegn key 정의 방법
```
    /*
     * @ManyToOne 
     *  : entity 와 참조 entity 간의 연관관계 설정 (ManyToOne, OneToMany 등등)
     *  : 최초 App 기동 시, JPA가 테이블 생성 전에 foriegn key 생성함을 막기 위해 FetchType.LAZY 설정
     *
     * @JoinColumn
     *  : 조인할 컬럼 설정, referenceColumnName = 참조 entity 컬럼명, name = 현재 entity 컬럼명
     *
     * 변수의 자료형은 참조할 entity class 객체로 설정
     */

    @ManyToOne(fetch=FetchType.LAZY)
    @JoinColumn(referencedColumnName="mId" ,name = "ancCommenterId")
    private Members ancCommenterId;
```

##### - Default 값이 있는 column이 있는 entity는 어노테이션 추가
###### : column default 값이 정해져 있어도, null로 insert하는 경우 default 값이 아닌 null로 insert 됨
###### : @DynamicInsert = insert 시 null인 값은 아예 제외하도록 함
###### : @DynamicUpdate = update 시 null인 값은 아예 제외하도록 함, 추가 예정
