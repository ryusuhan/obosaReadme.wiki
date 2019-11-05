### Gradle 도입 배경
---

그동안 SSAFY 에서 웹 프로젝트를 진행해 오면서 빌드 툴로 Maven을 사용해 왔었습니다. 이번에는 다른 툴도 사용해 보자는 생각에 Gradle을 도입해 봤습니다. 결론적으로, Gradle을 도입하지 않는 이유는 이미 Maven이 익숙하고 Maven과 관련된 legacy code가 많아 변경하기가 부담스러운 경우 말고는 없는 것 같습니다. 사용성, 코드의 간결함, 속도 등 거의 모든 지표에서 Gradle이 우수하고, 특히 속도에서 큰 차이를 보였습니다.

### gradle 기본
---

gradle init 하면 다음과 같은 폴더 구조가 만들어 집니다.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a77c55d7-8666-4d6f-adc6-ade3750c0de7/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45EAM2FNUK%2F20191105%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20191105T015953Z&X-Amz-Expires=86400&X-Amz-Security-Token=AgoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIDBu0K3Gc2%2FWqYMj5jNiMOsDaqTVqGoNea8VAhES0wpcAiEA%2BR0IcDSUg7pSPHKS6Xk4JEkisvCfUYFhqrX3VHyFrbAq%2FAMIThAAGgwyNzQ1NjcxNDkzNzAiDCxJ2aoS4dG5ZRAh1CrZA7OIcwmJ5pGo%2F6%2BIpgB16IuJcbmr80RpY%2FJF5csc7VBng94IC5KY75h%2BkPE55tnQ19wEr3kdcLmrhrt3WiCvhMSAmDgQLSGyNclKWyJFqlhaPgxaa5Ow7u1jYW7GQBMiQj73WxC7lfMqWiIVHF0en6ExFTKPam0iQ7K626QH5DlYB6jVnBlawtxU%2Fojh84dG7n%2F3DlWvjCg0W2u4%2BEuW%2B17qerjgrDSu5BTJGO3QbfsfBoxGl0BFXFhOdjxIpCZIF51D%2BgBqchz7F8xY5zOS9Nu4UF6T%2FVq3o0w4xlWvrbXxGRIoDMYjQI0UUm3SqMH7fItzFOvf9Lsd7r8UrPFKP3ezoflpdyl8Qo9%2BN0lv5zqy7x3nG5XQwbEwSwyTVVFktfbFB1mFjwDAJuPOnKZhek85BhXermvkF59Ia6T9N0F8FaTjUqbyEVGNppRejCm2DVf8FNMWb2nQXFRT5chbtpuMpAq8ltxfI5tCwdnsB0tT4%2B0M1b0YDAQjDbAA1w9g6V6L2GMUeHBrFkU0%2FtrjyqbKc%2BXWie5J0Xe%2FtEN7D%2Bo4m9fRBNJgy9frRtd4nKQQTzujNEOed99QL28ipJ%2F94bSrOy3KMndZU8RAoAxCrYKbqKEYQRmnEWLuMOCUgu4FOrQBTQuqflGUL94nVEB1rmKZ4gYlvLWIlML8uhH%2FnCyItBiMqugr8Mhf9FYDI8yvEhYDdJlZj%2BxScxlVL1HwDMp1Af9IeHQcXAzHZgVx3wUM0%2BNyzIxHgefda1nWdJTckBHLsSY%2Fr1A11oIUDzxu5T%2Bc%2FGAlmxfCZcoj%2BdPz%2BtJPVq8925aGd6xlOZcT0%2FNt%2FUmXJEuWK5cpLPtBhwuwbL1WiZcJeFLLR0Lxv5%2BBge%2FlKRk5EZjo&X-Amz-Signature=b599d40bc452fb3289d62978ad2e9f3b09579308abd72881d825de8433e0dc4c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

1. 현재 프로젝트를 configure 하는 build script
2. 실행 가능한 Gradle Wrapper JAR
3. Gradle Wrapper configuration properties
4. unix 기반 os에서 실행 가능한 Gradle Wrapper 스크립트
5. window os 에서 실행 가능한 Gradle Wrapper 스크립트
6. Gradle build 를 configure 하는 settings 스크립트

Gradle은 Groovy 또는 kotlin 기반 DSL로 build task를 생성하거나 configure 하는 API들을 제공합니다.

> DSL(Domain Specific Language) 는 특정 영역의 문제 해결을 위한 제한된 언어로, HTML의 style을 입히기 위한 CSS, DB에 query를 날리기 위한 SQL, 반복되는 job들을 scheduling하기 위한 Cron, 정밀하게 String을 matching 하기 위한 Regular  Expression, 등등이 여기에 속합니다.   [quora_link](https://www.quora.com/What-is-a-DSL-domain-specific-language-How-does-it-differ-from-the-other-programming-languages#targetText=A%20DSL%20is%20a%20tool,Have%20a%20problem)

task 수행 시에

    >./gradlew [task] --scan

위와 같이 수행하면 build 결과를 graphical 하게 볼 수 있는 build-scan 에 접근 가능한 url이 나옵니다.

[https://scans.gradle.com/s/5lhapa7kbblki](https://scans.gradle.com/s/5lhapa7kbblki)

공홈에도 안내되어 있듯이 (Consider sharing a build scan the next time you are debugging something on StackOverflow) stackoverflow 같은데 질문 할 때 gist 같은 걸 첨부하는 것처럼 build scan 페이지를 첨부하면 답변자와 context를 공유하기에 편하고 좋을 것 같습니다.

## References

- https://docs.gradle.org/current/userguide/userguide.html
- https://bkim.tistory.com/13
- https://dzone.com/articles/gradle-vs-maven#:~:text=Gradle%20is%20based%20on%20a,things%20that%20do%20the%20work.%E2%80%9D