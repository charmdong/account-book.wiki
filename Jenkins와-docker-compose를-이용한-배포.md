# Docker

- EC2에서 docker로 jenkins 실행하기

```bash
docker run --name jenkins # jenkins 이름으로 도커 실행
-p 5000:8080 # 포트 매핑
-v /docker/jenkins:/var/jenkins_home # 젠킨스 정보 볼륨 매핑
-v /usr/bin/docker:/usr/bin/docker # jenkins에서 ec2에 설치된 docker 명령어 사용할 수 있도록 매핑
-v /usr/bin/docker-compose:/usr/bin/docker-compose # jenkins에서 ec2에 설치된 docker-compose 명령어 사용할 수 있도록 매핑
-v /var/run/docker.sock:/var/run/docker.sock # ec2와 jenkins에서 docker 공유?
-u root jenkins/jenkins # jenkins를 root 권한으로 실행
```

- item build 구성
    1. Shell
    
    ```bash
    echo "git pull..."
    # git pull - 볼륨 매핑한 ec2 디렉토리에 git 연결해둠
    git pull origin donggun/docker
    ```
    
    2. Gradle script
    
    ```bash
    clean
    build -x test
    ```
    
    3. Shell
    
    ```bash
    echo "docker build…"
    docker build --build-arg DEPENDENCY=build/dependency -t chungdk1117/account-book .
    
    echo "docker login…"
    docker login -u 도커허브아이디 -p 도커허브비밀번호
    
    echo "docker push…"
    docker push chungdk1117/account-book
    
    echo "docker pull…"
    docker pull chungdk1117/account-book
    
    echo "docker compose up"
    docker-compose up
    ```
    
- docker-compose.yml

```yaml
version: "3"
services:

  spring-db:
    image: mysql:5.7
    volumes:
    - /data:/var/lib/mysql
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

- application.yml

```yaml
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
    org.hibernate.type: trace # query parameter ??
```

- Dockerfile

```docker
FROM openjdk:11
ARG JAR_FILE=build/libs/*.jar
COPY ${JAR_FILE} /application/
ENTRYPOINT ["java","-jar","/application/account-book-0.0.1-SNAPSHOT.jar"]
```

- Jenkins - Global Tool Configuration

<img src="https://user-images.githubusercontent.com/22736954/153704627-3bc61d3a-f33f-45b1-91fa-a0580e949947.png" width="500px"/>
