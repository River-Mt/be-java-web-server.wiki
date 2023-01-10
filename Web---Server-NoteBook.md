# 서블릿이란?
- Dynamic Web Page를 만들 대 사용되는 자바 기반의 웹 어플리케이션 프로그래밍 기술
- 웹 요청과 응답의 흐름을 간단한 메서드 호출만으로 체계적으로 다룰 수 있게 해주는 기술

# 서블릿의 특징
- Client의 Request에 대해 동적으로 작동하는 웹 애플리케이션 컴포넌트
- HTML을 사용하여 Response
- JAVA의 스레드를 이용하여 동작
- MVC 패턴에서의 컨트롤러로 이용됨
- HTTP 프로토콜 서비스를 지원하는 javax.servlet.HttpServlet 클래스를 상속받음
- UDP보다 속도가 느림
- HTML 변경 시 Servlet을 재 컴파일해야 하는 단점이 있다.

# 테스트코드 (assertThat 관련)
## isEqualTo
결과가 기대하는 값과 일치하는지 확인

```JAVA
@Test
void checkNumEqual() {
  int num = 1;
  assertThat(num).isEqualTo(1);
}
```

## assertThatThrownBy
Exception이 발생하는 케이스를 테스트 할 때 사용
```JAVA
@Test
void charAt_범위_밖() throws Exception {
    // given
    String input = "abc";

    // when, then
    assertThatThrownBy(() -> input.charAt(input.length()))
            .isInstanceOf(StringIndexOutOfBoundsException.class)
            .hasMessageContaining("String index out of range")
            .hasMessageContaining(String.valueOf(input.length()));
}
```
- Params : exception이 발생하는 메서드를 람다식으로 입력
- Chaining 
  - isInstanceOf : 예상되는 exception을 .class 형태로 입력
  - hasMessageContaining : exception 메시지에 입력되는 문자열이 포함되는지 확인