# Project

SSAFY Final Project 개인 중고 물품 경매 사이트 'OBOSA'



## Project Spec

WEB FrontEnd : Vue.js, Vuetify, Vuex

BackEnd : Java Springboot 2.1.9 RELEASE
	자바 버전 :  JAVA 8
	ORM 기술 : Hibernate JPA



## 서버 정보

|             |               역할                | host | Domain |
| :---------: | :-------------------------------: | :--: | :----: |
| **AWS EC2** |      Web Server & Reverse Proxy(Nginx)     |   ubuntu@13.124.253.169   |    obosa.ssafy.io    |
|             |      API 어플리케이션 서버 1      |   ubuntu@13.125.166.156	   |        |
|             | API 어플리케이션 서버 2 |   ubuntu@52.78.137.53   |        |
|             | Redis Server |   ubuntu@15.164.234.157   |        |
| **AWS RDS** |          MySQL DB Master Server          |   obosa-master.cpcceaqwm3sy.ap-northeast-2.rds.amazonaws.com   |        |
|             |          MySQL DB Slave Server1          |   obosa-slave1.cpcceaqwm3sy.ap-northeast-2.rds.amazonaws.com   |        |
| **AWS S3**  |       Remote 파일 스토리지        |   https://s3.console.aws.amazon.com/s3/buckets/obosa/   |        |

 

## 배포 단계(1차 스펙)

#### 1. ec2 접속

```cmd
ssh -i "keyfile" ubuntu@13.124.253.169 
```



#### 2. 파일전송

```cmd
scp -i "keyfile" "전송할 파일" ubuntu@13.124.253.169 :~/
```



#### 3. jar 실행

```cmd
java -jar "파일명"
```



#### 4. ec2에서 실시간 로그 보기

~~~cmd
tail -f "filename"
~~~



## 패키지 설명

|           패키지명           |                         간략한 설명                          |
| :--------------------------: | :----------------------------------------------------------: |
|  com.ssafy.obosa.annotation  |                   Custom Annotation을 저장                   |
|     com.ssafy.obosa.aop      | 어노테이션의 포인트컷 적용 시점(CRUD 중 R을 뺀 나머지에 적용하기 위해 사용) <br/>관점 지향 프로그래밍 도입 |
|    com.ssafy.obosa.config    |       AWS S3, Redis, Swagger, Jpa, Mvc 관련 설정 파일        |
|  com.ssafy.obosa.controller  |                     컨트롤러 관련 클래스                     |
| com.ssafy.obosa.enumeration  | Status Code, Response Message, Jwt 만료 기간 관련 Enum 클래스 |
|    com.ssafy.obosa.model     |                   dto, 도메인 관련 클래스                    |
| com.ssafy.obosa.registration |                       email 인증 관련                        |
|  com.ssafy.obosa.repository  |                  jpa repository 관련 클래스                  |
|   com.ssafy.obosa.service    |              Business Logic 관련 Service 클래스              |
|     com.ssafy.obosa.util     | 단방향/양방향 암호화를 위한 Utility 클래스 <br />AWS S3관련 Utility 클래스<br /> ImgHandler Component 클래스 |
|  com.ssafy.obosa.validation  |               Backend 유효성 검사 관련 클래스                |

---
<br />

## 최종 인프라 다이어그램 모델 구상도

![obosa architecture]( https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/obosa+Structure.png)

<br />

## ● BASE URL
obosa.ssafy.io

<br />

## ● OBOSA WIKI 바로가기
**OBOSA의 개발 과정을 알아보세요!**
- [git workflow](https://github.com/ryusuhan/obosaReadme/wiki/git-workflow)<br />
- [git commit rule](https://github.com/ryusuhan/obosaReadme/wiki/git-Commit-Rule)<br />
- [ENUM 적용하기](https://github.com/ryusuhan/obosaReadme/wiki/Enum-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)<br />
- [이메일 인증 구현](https://github.com/ryusuhan/obosaReadme/wiki/%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%9D%B8%EC%A6%9D)<br />
- [아임포트 결제 연동](https://github.com/ryusuhan/obosaReadme/wiki/%EC%95%84%EC%9E%84%ED%8F%AC%ED%8A%B8-%EA%B2%B0%EC%A0%9C-%EB%AA%A8%EB%93%88-%EC%97%B0%EB%8F%99)<br />
- [JWT WEB Token 기반 통신](https://github.com/ryusuhan/obosaReadme/wiki/JWT-WEB-Token-%EA%B8%B0%EB%B0%98-%ED%86%B5%EC%8B%A0)<br />
- [MAVEN 대신 GRADLE 사용하기](https://github.com/ryusuhan/obosaReadme/wiki/Maven-%EB%8C%80%EC%8B%A0-Gradle-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)<br />
- [DB Replication](https://github.com/ryusuhan/obosaReadme/wiki/DB-Replication)<br />
- [암호화](https://github.com/ryusuhan/obosaReadme/wiki/%EB%8B%A8%EB%B0%A9%ED%96%A5-%ED%95%B4%EC%8B%B1-%EC%95%94%ED%98%B8%ED%99%94-&-%EB%8C%80%EC%B9%AD%ED%82%A4-%EC%95%94%ED%98%B8%ED%99%94-%EA%B0%9C%EB%B0%9C)<br />
- [Logback을 이용한 Log 관리](https://github.com/ryusuhan/obosaReadme/wiki/Logback%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%9C-Log-%EA%B4%80%EB%A6%AC)<br />
- [Redis로 Caching하기](https://github.com/ryusuhan/obosaReadme/wiki/Redis%EB%A1%9C-Caching%ED%95%98%EA%B8%B0)<br />
- [Jenkins로 CI/CD 구현하기](https://github.com/ryusuhan/obosaReadme/wiki/Jenkins%EB%A1%9C-CI-CD-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)<br />
- [Nginx](https://github.com/ryusuhan/obosaReadme/wiki/Nginx)<br />