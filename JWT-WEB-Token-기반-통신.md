Welcome to the obosaReadme wiki!
## JWT

WEB/Mobile APP 개발을 하면 로그인 과정에서 반드시 **Cookie-Session**개념을 마주치게 된다.

이는 사용자 인증과 관련하여 기존의 방식들이다.

두가지 방식은 모두 널리 알려진 문제점이 존재하는데 대표적인 문제를 설명해보자면

1.  서버 확장시 **세션 정보의 동기화 문제**가 있다. 세션 정보가 동기화되지 않기 때문에 사용자는 인증을 진행하고도 인증되지 않았다는 응답을 받을 수 있다.

2.  **서버 / 세션 저장소의 부하**이다.
세선을 각 서버에 저장하지 않고 세션 전용 서버, DB에 저장한다고 해도 문제가 발생할 수 있다.
모든 요청 시에 해당 서버에 조회해야 한다. **DB에 부하**가 발생할 수 있다.

3.  **WEB/APP간의 Cookie-Session 처리 로직의 차이**가 있을 수 있다는 것이다.
기존의 Client는 WEB Browser만 있었지만 이제는 Mobile도 고려해야한다.
WEB과 Mobile의 처리 방식이 다르고 또 다른 Client가 생겨나면 또 다른 처리 방안을 고려해야한다.

이러한 문제점을 해결할 수 있는 최선의 방안으로 찾은 것이 **Token 기반의 통신**이다.

토큰은 서버의 상태를 저장하지 않고 Self-Contained이기 때문에 별도의 인증서버가 필요하지 않다. 또한 JSON 포맷으로 통신하기 때문에 Client 별 처리 방식과 별개로 Data 통신에 사용할 수 있다.



#### JWT's Architecture

```
AAA(Header).BBB(Payload).CCC(Signature)
```

의 구성으로 이루어져 있으며 각각을 설명하면

**Header**에는 토큰의 타입과 해싱 알고리즘을 포함한다.

**Payload**에는 실제 토큰으로 사용하려는 데이터가 담긴다. 각 데이터를 Claim이라고 한다.

**Signature**에는 Header와 Payload를 합친후 Secret키와 함께 Header의 해싱 알고리즘으로 해싱한 결과를 담는다.

각각의 JSON형태의 데이터를 **base64 인코딩** 후 .을 이용하여 합치면 하나의 JWT Token이 완성된다.



#### JWT 통신 과정

![obosa aesEncryption](https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/jwt.png)

**JWT의 기본적인 통신 과정**이다.

우리는 여기서 한단계 더 보안에 신경쓰기 위하여 만료 기한이 길지만 자원 접근 권한이 없는**Refresh Token**과 만료 기간이 짧지만 자원 접근 권한을 가지는 **AccessToken**을 함께 활용하는 방식을 사용하였다.



#### JWT의 단점 & 도입시 고려사항

1. Self-Contained : 토큰이 자체적으로 정보를 가진다는 것 자체로 문제가 발생할 수 있다.
   1-1. 토큰 자체 payload에 Claim Set을 저장하기 때문에 정보가 많아지면 길이가 늘어나 **네트워크 부하**를 초래할 수 있다.
   1-2. payload 부분에 정보를 넣는데 이는 암호화되지 않고 base64로 인코딩했을 뿐인 데이터이기 때문에 JWT를 탈취하게 되면 안에 있는 정보를 가져갈 수 있다.
   --> 이를 방지하기 위해 민감하지 않은 정보만 담아서 통신하도록 개발하였다.
2. 토큰은 Client Side에서 관리해야하기 때문에 **토큰을 저장해야 한다.**


#### Reference
https://sanghaklee.tistory.com/47

---