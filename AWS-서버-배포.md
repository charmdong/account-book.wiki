1.  gradle build
    
```
./gradlew build -x test && java -jar build/libs/account-book-docker.jar
```
    
2.  도커 이미지 생성 / 허브 업로드
    
3.  

```
# Dockerfile 생성
FROM openjdk:11
ARG JAR_FILE=build/libs/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]

# 도커 build
docker build --build-arg DEPENDENCY=build/dependency -t chungdk1117/account-book .

# 도커 push
docker push chungdk1117/account-book
```

3\. AWS 인스턴스 생성

a. 인스턴스 생성 - Amazon Linux 2
![Unknown-1](https://user-images.githubusercontent.com/24769585/152668020-4dbbad6d-39d0-4dc8-860a-670837254c54.png)

b. 보안 그룹 생성 - 로컬 ip 접근 추가
![Unknown-2](https://user-images.githubusercontent.com/24769585/152668017-d5504b11-0260-4354-8f6f-3dded864b135.png)
c. SSH로 서버 Access
```
# local cmd에서 pem키 있는 디렉토리로 이동 후 권한 부여
chmod 400 account-book-key.pem

# ssh -i <pem키 이름> 퍼블릭DNS
ssh -i "account-book-key.pem" ec2-user@ec2-3-38-191-204.ap-northeast-2.compute.amazonaws.com
```

![](blob:https://machine-kmg.atlassian.net/151ea7ae-2b75-4be9-8357-830f064d3592#media-blob-url=true&id=ddab911f-e78f-467a-9033-566ee32747a1&collection=contentId-53182465&contextId=53182465&mimeType=image%2Fpng&name=image-20220123-075031.png&size=169211&height=455&width=808&alt=)

4\. 도커 설치 / 이미지 pull
```
$ sudo yum install docker

 - 위 명령어를 통해 도커를 설치해주시고 중간에 y를 눌러줍니다.

$ sudo systemctl start docker 

 - 위 명령어를 통해 도커를 실행시킵니다.

$ sudo usermod -aG docker $USER

 - 위 명령어는 docker 명령어 사용 시 sudo 권한 없이 사용하기 위함

$ sudo docker pull chungdk1117/account-book

 - 위 명령어를 통해 도커허브에 올라간 스프링부트 도커 이미지를 pull 받습니다.

$ sudo sudo docker run -p 80:80 chungdk1117/account-book

 - 해당 명령어로 80번 포트에 스프링부트를 실행합니다. 아래와 같이 스프링부트가 올라가면 성공입니다.
```

5\. 도커 compose
```
#docker-compose 설치
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose 

# 바이너리 실행 권한 부여 
sudo chmod +x /usr/local/bin/docker-compose 

# docker-compose 설치되었는지 확인 
docker-compose --version
```

6\. 도커 compose 권한 부여 (sudo 사용하면서 오류 발생)

```
오류 발생.
sudo: docker-compose: 명령이 없습니다
```

sudo 권한에서 PATH 경로에 docker-compose 가 설치되어 있는 경로가 빠진 경우

docker-compose 경로는 /usr/local/bin 에 위치하는데, PATH를 살펴보면 해당경로에는 없다.

```
$ sudo env

# 출력문
...
PATH=/sbin:/bin:/usr/sbin:/usr/bin
...
```

sudo PATH 권한 설정

```
$ sudo vi /etc/sudoers

...
# 이전 설정은 주석처리
# Defaults secure_path = /sbin:/bin:/usr/sbin:/usr/bin
# 위의 코드에 '/usr/local/bin' 추가된 것이 아랫줄.(해당 dir이 docker-compose 경로이다.)
Defaults secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin
...
```

-   gradle build fail issue
    
    -   querydsl SourcesDir clean 하면 왼쪽 디렉토리에서 /querydsl 파일이 클린되면서 빌드 complete !
        

![](blob:https://machine-kmg.atlassian.net/14a9c27a-6396-4421-81d5-76c13ca5f5b8#media-blob-url=true&id=b6797281-7b91-4e72-91cc-e9f61d0d8d8f&collection=contentId-53182465&contextId=53182465&mimeType=image%2Fpng&name=image-20220123-075706.png&size=156514&height=332&width=804&alt=)