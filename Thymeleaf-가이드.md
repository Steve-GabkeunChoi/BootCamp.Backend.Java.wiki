Thymeleaf는 HTML 기반 서버 사이드 템플릿 엔진(Server-Side Template Engine)으로
Spring Boot와 자연스럽게 통합되는 템플릿 기술입니다.
HTML 안에서 변수 출력, 조건문, 반복문 등의 로직을 적용할 수 있습니다.

---

📄 **목차**

1. Thymeleaf란?
2. Thymeleaf의 주요 특징
3. 프로젝트 설정
4. 기본 문법
5. Controller와 View 연동
6. 레이아웃 구성 예시
7. 자주 발생하는 오류
8. 참고자료

---

1. **Thymeleaf란?**

Thymeleaf는 템플릿 렌더링 시 서버 데이터를 HTML에 자연스럽게 바인딩하는 기술입니다.
순수 HTML 파일을 그대로 브라우저에서 열어도 구조가 깨지지 않고,
Spring MVC Model과 쉽게 연동되는 것이 특징입니다.

---

2. **Thymeleaf의 주요 특징**

* 순수 HTML로 열어도 정상적으로 표시됨 (Natural Template)
* 스프링 MVC 모델(Model)과 쉽게 연결
* 조건문, 반복문, 변수 출력 지원
* 레이아웃 구성 지원
* 서버 사이드 렌더링(SSR) 방식으로 SEO에 유리

---

3. **프로젝트 설정**

**Gradle 설정 예시**
의존성에 `spring-boot-starter-thymeleaf` 추가

**디렉토리 구조**

* templates/
* static/
* Controller, Model 구성

---

4. **기본 문법**

**• 변수 출력**
`th:text="${변수}"`
HTML 태그 내부에 모델 데이터를 삽입할 때 사용

**• 조건문 (if/unless)**
`th:if`, `th:unless`를 사용해 조건부 렌더링 가능

**• 반복문 (each)**
`th:each="item : ${list}"`
리스트 데이터를 반복 출력

**• 링크 처리**
`th:href="@{/list}"`

**• 폼 처리 (POST)**
`th:action="@{/post}"`
`th:object="${form}"`
`th:field`로 필드 매핑

---

5. **Controller와 View 연동**

**Controller 예시**
Model 객체에 값을 담아 Thymeleaf 템플릿에 전달

**HTML 예시**
`<p th:text="${name}"></p>`
Controller에서 전달한 값이 그대로 표시됨

---

6. **레이아웃 구성 예시**

**(1) Fragment 방식**
`th:replace`, `th:insert` 사용
공통 헤더/푸터 분리 가능

**(2) Thymeleaf Layout Dialect 방식**
레이아웃 템플릿을 지정하고 특정 부분만 바꿔서 렌더링

---

7. **자주 발생하는 오류**

* Could not resolve view
  → templates 경로 확인 필요
* 날짜 포맷 오류
  → `${#temporals.format(date,'yyyy-MM-dd')}` 사용
* 템플릿 경로 불일치
  → Controller return 경로와 templates 폴더 위치 체크

---

8. **참고자료**

* Thymeleaf 공식 사이트
https://www.thymeleaf.org/

* Spring Boot + Thymeleaf 공식 가이드
https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#using.build-systems

* Thymeleaf 문법 기본 가이드
https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html

* Thymeleaf Layout Dialect
https://ultraq.github.io/thymeleaf-layout-dialect/

---
