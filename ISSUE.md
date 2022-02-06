### 2022.02.06 Sun [Docker run/start]
- 도커 컨테이너 생성/실행 <br>
docker run --name jenkins -p 5000:8080 -v /docker/jenkins:/var/jenkins_home -v /usr/bin/docker:/usr/bin/docker -v /var/run/docker.sock:/var/run/docker.sock -u root jenkins/jenkins

- 도커 컨테이너 실행 <br>
docker start Jenkins

### 2022.02.06 Sun [Jenkins Gradle 배포 오류]
<img width="1416" alt="스크린샷 2022-02-06 오후 4 06 28" src="https://user-images.githubusercontent.com/24769585/152671053-0bd67fce-eadc-419c-a910-f9d05cca8e46.png">

* #### 해결 방법
[https://incomeplus.tistory.com/284](https://incomeplus.tistory.com/284)