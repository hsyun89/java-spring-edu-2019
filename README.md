# java-spring-edu-2019

멀티캠퍼스 빅데이터 과정(2019.05~08)에서 쓰던 Eclipse 워크스페이스입니다.
Java 기초부터 웹, Servlet·JSP, Spring MVC까지 수업 실습 코드가 프로젝트별로 들어 있습니다.

그날그날 정리한 내용은 [TIL-2019](https://github.com/hsyun89/TIL-2019)에, 이어지는 실습(Hadoop 등)은 [java-spring-edu-2019-2](https://github.com/hsyun89/java-spring-edu-2019-2)에 있습니다.

## 프로젝트

배운 순서대로 적었습니다.

| 프로젝트 | 내용 |
|---|---|
| `javaexam` | Java 기초(`day1`~`day13`), 람다(`lamdaexam`), 스레드(`threadexam`), 입출력, 내부 클래스, JDBC(`jdbcexam`) |
| `edu` | HTML, CSS, JavaScript(`jsexam`), jQuery(`jqexam`), Ajax 실습 |
| `sedu` | Servlet·JSP: GET/POST, 포워드·리다이렉트, 세션, 파일 업로드, WebSocket 채팅 |
| `mvc` | Servlet MVC 패턴, DAO를 JDBC와 MyBatis로 각각 구현, JUnit 테스트 |
| `springioc`, `springioclab` | Spring IoC: XML 빈 설정, 의존성 주입 예제와 실습 문제 |
| `springedu` | Spring MVC: 컨트롤러, 요청 파라미터, 모델, 파일 업로드, 예외 처리, 로그, MyBatis |
| `springnews` | Spring MVC + MyBatis 뉴스 게시판 실습 |
| `d3edu` | D3.js 시각화, SVG, 지도 실습 |
| `trainproj` | 1차 팀 프로젝트 [train-together](https://github.com/hsyun89/train-together)의 작업 사본 |
| `codingtest` | 코딩 테스트 연습(프로그래머스 해시·정렬·스택/큐·DFS 문제 등) |

## 참고

- Eclipse 워크스페이스를 통째로 올려서 `.metadata/`, `Servers/`, `bin/`, `target/` 같은 설정·빌드 파일도 함께 들어 있습니다.
- 지도 예제의 Google API 키는 `YOUR_GOOGLE_API_KEY` 자리 표시로 바꿔 두었습니다. DB 접속 정보는 수업용 로컬 Oracle 계정 그대로입니다.
