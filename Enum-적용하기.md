기존에 클라이언트에 응답 메시지를 전달할 때, `public static final String` 으로 선언한 상수 값들을 사용하고 있었다.

![image](https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/response_message_static_final.png)

<br />
이런 방식의 문제점이 몇가지가 있었는데,


* 응답 메시지의 type이 String으로만 들어오면 되기 때문에, 유효한 응답 메시지인지 검사하기가 어렵다.
* 인자를 String 으로 받기 때문에 `ResponseMessage`를 사용하는 메서드의 signature만 가지고 의도를 파악하기 어렵다.
* `public static final String` 이라는 부분이 반복된다.

특히 임의의 String 값을 넣어도 메서드가 동작하는 것이 껄끄러워서 enum으로 리팩토링 했다.

![image](https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/response_message_static_final.png)

<br />
`ResponseMessage`를 사용하는 부분에서도 다음과 같이 변경해 주었다.

### Before

```
public DefaultRes(final StatusCode status, final String message)
```

### After

```
public DefaultRes(final StatusCode status, final ResponseMessage message)
```

인자로 String 대신 `ResponseMessage`를 받으므로 임의의 String 값이 들어올 수 없고, ResponseMessage 클래스의 메서드들도 사용할 수 있게 되었다.

## References

* http://woowabros.github.io/tools/2017/07/10/java-enum-uses.html