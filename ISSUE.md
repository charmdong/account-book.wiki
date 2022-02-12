### 2022.02.06 Sun [Docker run/start]
- 도커 컨테이너 생성/실행 <br>
docker run --name jenkins -p 5000:8080 -v /docker/jenkins:/var/jenkins_home -v /usr/bin/docker:/usr/bin/docker -v /var/run/docker.sock:/var/run/docker.sock -u root jenkins/jenkins

- 도커 컨테이너 실행 <br>
docker start Jenkins

### 2022.02.06 Sun [Jenkins Gradle 배포 오류]
<img width="1416" alt="스크린샷 2022-02-06 오후 4 06 28" src="https://user-images.githubusercontent.com/24769585/152671053-0bd67fce-eadc-419c-a910-f9d05cca8e46.png">

* #### 해결 방법
[https://incomeplus.tistory.com/284](https://incomeplus.tistory.com/284)

### 2022.02.12 Sat [Jenkins에서 docker-compose up 실행 시, ready for connection:mysql 이후 exited with code 1 에러 발생]
- mysql 볼륨을 매핑하지 않아서 생긴 에러.
- [Mysql 볼륨 매핑](https://stackoverflow.com/questions/52698909/mysql-docker-container-exited-with-code-1/52699154)