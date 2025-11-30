<h1># 📘 Thymeleaf 가이드</h1>
<p>Thymeleaf는 HTML 기반의 **서버 사이드 템플릿 엔진(Server-Side Template Engine)**으로,<br>
Spring Boot와 가장 자연스럽게 통합되는 템플릿 기술입니다.<br>
HTML 파일 안에서 변수를 출력하거나, 조건문/반복문과 같은 로직을 적용할 수 있습니다.</p>
<hr>
<h1>## 📑 목차</h1>
<ol>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#thymeleaf%EB%9E%80">Thymeleaf란?</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#thymeleaf%EC%9D%98-%EC%A3%BC%EC%9A%94-%ED%8A%B9%EC%A7%95">Thymeleaf의 주요 특징</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95">프로젝트 설정</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EA%B8%B0%EB%B3%B8-%EB%AC%B8%EB%B2%95">기본 문법</a></p>
<ul>
<li>
<p>변수 출력</p>
</li>
<li>
<p>조건문</p>
</li>
<li>
<p>반복문</p>
</li>
<li>
<p>링크 처리</p>
</li>
<li>
<p>폼 처리</p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#controller%EC%99%80-view-%EC%97%B0%EB%8F%99">Controller와 View 연동</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EA%B5%AC%EC%84%B1-%EC%98%88%EC%8B%9C">레이아웃 구성 예시</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EC%9E%90%EC%A3%BC-%EB%B0%9C%EC%83%9D%ED%95%98%EB%8A%94-%EC%98%A4%EB%A5%98%EC%99%80-%ED%95%B4%EA%B2%B0%EB%B2%95">자주 발생하는 오류와 해결법</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EC%B6%94%EA%B0%80-%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C">추가 참고자료</a></p>
</li>
</ol>
<hr>
<h1>## 1. Thymeleaf란?</h1>
<p>Thymeleaf는 HTML을 템플릿으로 사용하여 <strong>서버에서 데이터를 바인딩해 동적 페이지를 생성하는 기술</strong>입니다.</p>
<p>주요 목적:</p>
<ul>
<li>
<p>HTML을 그대로 브라우저에서 미리 보기 가능</p>
</li>
<li>
<p>Spring MVC와 자연스럽게 통합</p>
</li>
<li>
<p>서버 데이터(Model 객체)를 HTML로 렌더링</p>
</li>
</ul>
<hr>
<h1>## 2. Thymeleaf의 주요 특징</h1>

기능 | 설명
-- | --
Natural Templates | 브라우저에서 그대로 열어도 깨지지 않는 HTML
Spring MVC 통합 | Model 데이터 자동 매핑
표현식 | ${}, th:if, th:each 등 활용
확장 가능 | 유틸리티 객체, 사용자 정의 Dialect


<hr>
<h1>## 3. 프로젝트 설정</h1>
<h3>📌 Gradle</h3>
<pre><code class="language-gradle">dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
</code></pre>
<h3>📌 디렉토리 구조</h3>
<pre><code>src/main/resources/templates/
    └─ example.html
</code></pre>
<p>Spring은 기본적으로 <code inline="">templates/</code> 폴더 내부 HTML을 자동 인식합니다.</p>
<hr>
<h1>## 4. 기본 문법</h1>
<h3>### ✔ 변수 출력</h3>
<pre><code class="language-html">&lt;p th:text="${username}"&gt;홍길동&lt;/p&gt;
</code></pre>
<hr>
<h3>### ✔ 조건문</h3>
<pre><code class="language-html">&lt;p th:if="${user.active}"&gt;활성 사용자입니다.&lt;/p&gt;
&lt;p th:unless="${user.active}"&gt;비활성 사용자입니다.&lt;/p&gt;
</code></pre>
<hr>
<h3>### ✔ 반복문</h3>
<pre><code class="language-html">&lt;tr th:each="item : ${items}"&gt;
    &lt;td th:text="${item.id}"&gt;1&lt;/td&gt;
    &lt;td th:text="${item.name}"&gt;상품명&lt;/td&gt;
&lt;/tr&gt;
</code></pre>
<hr>
<h3>### ✔ 링크 처리</h3>
<pre><code class="language-html">&lt;a th:href="@{/posts/{id}(id=${post.id})}"&gt;상세보기&lt;/a&gt;
</code></pre>
<hr>
<h3>### ✔ Form 처리 (POST)</h3>
<pre><code class="language-html">&lt;form th:action="@{/posts}" method="post" th:object="${post}"&gt;
    &lt;input type="text" th:field="*{title}" placeholder="제목"&gt;
    &lt;textarea th:field="*{content}" placeholder="내용"&gt;&lt;/textarea&gt;
    &lt;button type="submit"&gt;등록&lt;/button&gt;
&lt;/form&gt;
</code></pre>
<hr>
<h1>## 5. Controller와 View 연동</h1>
<h3>📌 Controller 예시</h3>
<pre><code class="language-java">@Controller
public class PostController {

    @GetMapping("/posts/{id}")
    public String detail(@PathVariable Long id, Model model) {
        Post post = postService.getPost(id);
        model.addAttribute("post", post);
        return "post/detail";  // templates/post/detail.html
    }
}
</code></pre>
<h3>📌 HTML 예시</h3>
<pre><code class="language-html">&lt;h2 th:text="${post.title}"&gt;제목&lt;/h2&gt;
&lt;p th:text="${post.content}"&gt;내용&lt;/p&gt;
</code></pre>
<hr>
<h1>## 6. 레이아웃 구성 예시</h1>
<p>Thymeleaf는 레이아웃을 구성할 때 다음 두 가지 방식을 많이 사용합니다:</p>
<h3>✔ (1) Fragment 방식</h3>
<p><strong>layout/header.html</strong></p>
<pre><code class="language-html">&lt;header th:fragment="header"&gt;
    &lt;h1&gt;My Site&lt;/h1&gt;
&lt;/header&gt;
</code></pre>
<p><strong>example.html</strong></p>
<pre><code class="language-html">&lt;html&gt;
&lt;body&gt;
    &lt;div th:replace="layout/header :: header"&gt;&lt;/div&gt;

    &lt;h2&gt;본문 내용&lt;/h2&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h3>✔ (2) Thymeleaf Layout Dialect (선택)</h3>
<pre><code class="language-gradle">implementation 'nz.net.ultraq.thymeleaf:thymeleaf-layout-dialect'
</code></pre>
<p><strong>레이아웃 활용</strong></p>
<pre><code class="language-html">&lt;html layout:decorate="~{layouts/base}"&gt;
&lt;div layout:fragment="content"&gt;
    본문 영역
&lt;/div&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h1>## 7. 자주 발생하는 오류와 해결법</h1>
<h3>✔ 1) 템플릿이 렌더링되지 않음</h3>
<p><strong>원인:</strong> HTML이 <code inline="">templates/</code> 폴더가 아닌 다른 위치에 있음<br>
→ 반드시 <code inline="">src/main/resources/templates/</code> 안에 위치</p>
<hr>
<h3>✔ 2) “Could not resolve view” 오류</h3>
<p>Controller에서 return하는 경로가 잘못됨</p>
<pre><code>return "post/detail";  // detail.html
</code></pre>
<hr>
<h3>✔ 3) 날짜 포맷 오류</h3>
<p><code inline="">#temporals.format()</code> 사용해야 함</p>
<pre><code class="language-html">&lt;p th:text="${#temporals.format(post.createdAt, 'yyyy-MM-dd HH:mm')}"&gt;&lt;/p&gt;
</code></pre>
<hr>
<h1>## 8. 추가 참고자료</h1>
<ul>
<li>
<p>공식 문서: <a href="https://www.thymeleaf.org/documentation.html">https://www.thymeleaf.org/documentation.html</a></p>
</li>
<li>
<p>Spring + Thymeleaf 가이드: <a href="https://spring.io/guides/gs/handling-form-submission">https://spring.io/guides/gs/handling-form-submission</a></p>
</li>
<li>
<p>Layout Dialect: <a href="https://ultraq.github.io/thymeleaf-layout-dialect/">https://ultraq.github.io/thymeleaf-layout-dialect/</a></p>
</li>
</ul>
<hr>
<h1>✔ 필요한 경우 아래 버전도 만들어줄 수 있음</h1>
<ul>
<li>
<p><strong>입문자용 1페이지 요약 버전</strong></p>
</li>
<li>
<p><strong>Spring Boot + CRUD 실전 예제 버전</strong></p>
</li>
<li>
<p><strong>템플릿 오류 해결만 정리한 Troubleshooting 버전</strong></p>
</li>
<li>
<p><strong>Wiki 항목 여러 페이지로 나누는 구조 설계</strong></p>
</li>
</ul>
<p>원하는 스타일 있으면 알려줘!</p></body></html>좋습니다. **GitHub Wiki에 바로 붙여넣어도 되는 형식(제목/목차/본문/예제 포함)**으로
**“Thymeleaf 기본 개념 + 실전 예제 + 스프링부트와의 통합 방식”**을 정리해서 제공해드릴게요.

아래 문서는 **Wiki 스타일(간결 + 구조적 + 코드 예제 포함)**로 구성했습니다.

---

# # 📘 Thymeleaf 가이드

Thymeleaf는 HTML 기반의 **서버 사이드 템플릿 엔진(Server-Side Template Engine)**으로,
Spring Boot와 가장 자연스럽게 통합되는 템플릿 기술입니다.
HTML 파일 안에서 변수를 출력하거나, 조건문/반복문과 같은 로직을 적용할 수 있습니다.

---

# ## 📑 목차

1. [[Thymeleaf란?](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#thymeleaf%EB%9E%80)](#thymeleaf란)
2. [[Thymeleaf의 주요 특징](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#thymeleaf%EC%9D%98-%EC%A3%BC%EC%9A%94-%ED%8A%B9%EC%A7%95)](#thymeleaf의-주요-특징)
3. [[프로젝트 설정](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)](#프로젝트-설정)
4. [[기본 문법](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EA%B8%B0%EB%B3%B8-%EB%AC%B8%EB%B2%95)](#기본-문법)

   * 변수 출력
   * 조건문
   * 반복문
   * 링크 처리
   * 폼 처리
5. [[Controller와 View 연동](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#controller%EC%99%80-view-%EC%97%B0%EB%8F%99)](#controller와-view-연동)
6. [[레이아웃 구성 예시](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EA%B5%AC%EC%84%B1-%EC%98%88%EC%8B%9C)](#레이아웃-구성-예시)
7. [[자주 발생하는 오류와 해결법](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EC%9E%90%EC%A3%BC-%EB%B0%9C%EC%83%9D%ED%95%98%EB%8A%94-%EC%98%A4%EB%A5%98%EC%99%80-%ED%95%B4%EA%B2%B0%EB%B2%95)](#자주-발생하는-오류와-해결법)
8. [[추가 참고자료](https://chatgpt.com/c/6916e533-49d8-8323-b3b8-94da994fd4a7#%EC%B6%94%EA%B0%80-%EC%B0%B8%EA%B3%A0%EC%9E%90%EB%A3%8C)](#추가-참고자료)

---

# ## 1. Thymeleaf란?

Thymeleaf는 HTML을 템플릿으로 사용하여 **서버에서 데이터를 바인딩해 동적 페이지를 생성하는 기술**입니다.

주요 목적:

* HTML을 그대로 브라우저에서 미리 보기 가능
* Spring MVC와 자연스럽게 통합
* 서버 데이터(Model 객체)를 HTML로 렌더링

---

# ## 2. Thymeleaf의 주요 특징

| 기능                | 설명                             |
| ----------------- | ------------------------------ |
| Natural Templates | 브라우저에서 그대로 열어도 깨지지 않는 HTML     |
| Spring MVC 통합     | `Model` 데이터 자동 매핑              |
| 표현식               | `${}`, `th:if`, `th:each` 등 활용 |
| 확장 가능             | 유틸리티 객체, 사용자 정의 Dialect        |

---

# ## 3. 프로젝트 설정

### 📌 Gradle

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

### 📌 디렉토리 구조

```
src/main/resources/templates/
    └─ example.html
```

Spring은 기본적으로 `templates/` 폴더 내부 HTML을 자동 인식합니다.

---

# ## 4. 기본 문법

### ### ✔ 변수 출력

```html
<p th:text="${username}">홍길동</p>
```

---

### ### ✔ 조건문

```html
<p th:if="${user.active}">활성 사용자입니다.</p>
<p th:unless="${user.active}">비활성 사용자입니다.</p>
```

---

### ### ✔ 반복문

```html
<tr th:each="item : ${items}">
    <td th:text="${item.id}">1</td>
    <td th:text="${item.name}">상품명</td>
</tr>
```

---

### ### ✔ 링크 처리

```html
<a th:href="@{/posts/{id}(id=${post.id})}">상세보기</a>
```

---

### ### ✔ Form 처리 (POST)

```html
<form th:action="@{/posts}" method="post" th:object="${post}">
    <input type="text" th:field="*{title}" placeholder="제목">
    <textarea th:field="*{content}" placeholder="내용"></textarea>
    <button type="submit">등록</button>
</form>
```

---

# ## 5. Controller와 View 연동

### 📌 Controller 예시

```java
@Controller
public class PostController {

    @GetMapping("/posts/{id}")
    public String detail(@PathVariable Long id, Model model) {
        Post post = postService.getPost(id);
        model.addAttribute("post", post);
        return "post/detail";  // templates/post/detail.html
    }
}
```

### 📌 HTML 예시

```html
<h2 th:text="${post.title}">제목</h2>
<p th:text="${post.content}">내용</p>
```

---

# ## 6. 레이아웃 구성 예시

Thymeleaf는 레이아웃을 구성할 때 다음 두 가지 방식을 많이 사용합니다:

### ✔ (1) Fragment 방식

**layout/header.html**

```html
<header th:fragment="header">
    <h1>My Site</h1>
</header>
```

**example.html**

```html
<html>
<body>
    <div th:replace="layout/header :: header"></div>

    <h2>본문 내용</h2>
</body>
</html>
```

---

### ✔ (2) Thymeleaf Layout Dialect (선택)

```gradle
implementation 'nz.net.ultraq.thymeleaf:thymeleaf-layout-dialect'
```

**레이아웃 활용**

```html
<html layout:decorate="~{layouts/base}">
<div layout:fragment="content">
    본문 영역
</div>
</html>
```

---

# ## 7. 자주 발생하는 오류와 해결법

### ✔ 1) 템플릿이 렌더링되지 않음

**원인:** HTML이 `templates/` 폴더가 아닌 다른 위치에 있음
→ 반드시 `src/main/resources/templates/` 안에 위치

---

### ✔ 2) “Could not resolve view” 오류

Controller에서 return하는 경로가 잘못됨

```
return "post/detail";  // detail.html
```

---

### ✔ 3) 날짜 포맷 오류

`#temporals.format()` 사용해야 함

```html
<p th:text="${#temporals.format(post.createdAt, 'yyyy-MM-dd HH:mm')}"></p>
```

---

# ## 8. 추가 참고자료

* 공식 문서: [https://www.thymeleaf.org/documentation.html](https://www.thymeleaf.org/documentation.html)
* Spring + Thymeleaf 가이드: [https://spring.io/guides/gs/handling-form-submission](https://spring.io/guides/gs/handling-form-submission)
* Layout Dialect: [https://ultraq.github.io/thymeleaf-layout-dialect/](https://ultraq.github.io/thymeleaf-layout-dialect/)

---

# ✔ 필요한 경우 아래 버전도 만들어줄 수 있음

* **입문자용 1페이지 요약 버전**
* **Spring Boot + CRUD 실전 예제 버전**
* **템플릿 오류 해결만 정리한 Troubleshooting 버전**
* **Wiki 항목 여러 페이지로 나누는 구조 설계**

원하는 스타일 있으면 알려줘!
