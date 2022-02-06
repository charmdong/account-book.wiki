application.yml

```
spring:

  # docker image
  datasource:
    url: jdbc:mysql://spring-db:3306/accountdb?serverTimezone=UTC
    username: root
    password: root
    driver-class-name: com.mysql.cj.jdbc.Driver

  # JPA Setting
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        #show_sql: true
        format_sql: true

# Logging Setting
logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.type: trace
```

docker-compose.yml
```
version: "3"
services:

  spring-db:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: accountdb
      MYSQL_ROOT_PASSWORD: root
      MYSQL_ROOT_HOST: '%'
    ports:
      - 3306:3306

  application:
    build: .
    image: chungdk1117/account-book
    ports:
      - 8080:8080
    depends_on:
      - spring-db
```

application.yml에서 datasource.url은 docker-compose를 이용해 연결할 db의 경로를 기재해야 한다. docker-compose를 이용해 우리가 사용할 database에 대한 정보는 docker-compose.yml의 services.spring-db에 등록되어 있다. 그래서 ```jdbc:mysql://spring-db:3306/accountdb?serverTimezone=UTC``` 이렇게 등록해줌 

expose와 ports 모두 컨테이너 포트를 노출 시키는 것이지만 expose는 호스트 내부의 다른 컨테이너들만 액세스가 가능하고 ports로 노출하면 ports에 설정한 호스트 포트번호로 호스트 외부의 다른 호스트들도 호스트 포트번호로 액세스가 가능합니다.