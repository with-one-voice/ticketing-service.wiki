## 1. 문제 상황

- 서비스 계층에서 Session 엔티티를 조회한 후, 연관된 Show 엔티티에 접근하려는 시점에LazyInitializationException 예외가 발생

```java
@Transactional
public SessionDetailResponseDto getSessionDetail(UUID sessionId) {
    Session session = sessionRepository.findById(sessionId).orElseThrow();

    // 트랜잭션이 종료된 상태에서 Lazy 객체에 접근 → 예외 발생
    session.getShow().getId(); 
}
```

## 2. 원인 분석

> Hibernate의 지연로딩(Lazy Loading)

```java
@Entity
class Session {
    @ManyToOne(fetch = FetchType.LAZY)
    private Show show;
}
```
- 엔티티 관계에 fetch = FetchType.LAZY로 설정되어 있으면, 실제 연관 엔티티는 **프록시 객체**로만 주입됨.
- 해당 연관 객체(Show)에 접근하는 순간에 Hibernate는 <strong>DB에서 실제 데이터를 조회</strong>하려 함.</li>

> Hibernate 세션 종료 시점과 LAZY 초기화 시점의 충돌

- Hibernate가 데이터를 가져오려면 영속성 컨텍스트(Session)가 **열려 있어야 함**
- 트랜잭션이 끝난 후 Lazy 필드에 접근하면 이미 세션이 닫혀서 **DB 조회 불가 → 예외 발생**

> 발생한 맥락

- sessionRepository.findById() 호출 → Session 객체 조회
- 연관된 Show는 Lazy 로딩이라 프록시 상태
- 이후 트랜잭션 없이 session.getShow() 접근 시 → 예외 발생

## 3. 해결 방안

> 서비스 계층에 @Transactional(readOnly = true) 적용

```java
@Override
@Transactional(readOnly = true)
public SessionDetailResponseDto getSessionDetail(UUID sessionId) {
    Session session = sessionRepository.findById(sessionId).orElseThrow();
    session.getShow().getId(); // 트랜잭션 안이므로 Lazy 로딩 OK
}
```

- 트랜잭션 내에서 Lazy 객체 접근 → Hibernate 세션 유지
- 조회 작업은 readOnly를 설정해 성능 최적화 가능

## 4. 왜 환경이 바뀌면 Lazy 예외가 발생하나?

> 개발 환경에 따라 예외 여부가 달라질 수 있음

- 트랜잭션 설정, 자동 구성 여부(Spring Boot), @Transactional 적용 위치 등의 차이로 인해 LazyInitializationException이 **한쪽 환경에선 발생하고, 다른 쪽에선 발생하지 않을 수 있음**

> 가능한 원인들

원인 | 설명
-- | --
@Transactional 어노테이션이 적용되지 않음 | 환경에 따라 자동 설정이 되거나 누락됐을 수 있음
테스트 도구의 설정 차이 | 테스트 실행 방식에 따라서 트랜잭션 컨텍스트가 다르게 적용될 수 있음
IDE or 빌드툴 차이 | gradle 설정 등에서 proxyTargetClass, AOP 설정 누락 가능성
JPA 설정 또는 자동 설정 차이 | @EnableTransactionManagement 누락, 또는 @SpringBootApplication(scanBasePackages = ...)이 누락돼서 제대로 스캔 안 되는 경우

## 5. 추가 해결 방안

> Repository에서 Fetch Join 사용

- Lazy 필드 → 즉시 로딩으로 전환됨
- 성능 향상, 예외 발생 줄음

> EntityGraph 사용

```java
@EntityGraph(attributePaths = {&quot;show&quot;})
Optional&lt;Session&gt; findById(UUID id);
```

> 선언적으로 특정 연관 엔티티를 미리 로딩

- DTO Projection (JPA 쿼리에서 바로 DTO 생성)
<ul>
<li>Lazy 접근 자체가 필요 없도록 설계</li>
</ul>
</li>
<li>
<p>Hibernate 트랜잭션 설정 점검 (환경 차이 대응)</p>
<pre><code class="language-jsx">@EnableTransactionManagement
public class AppConfig {
    @Bean
    public PlatformTransactionManager transactionManager() {
        return new JpaTransactionManager(entityManagerFactory);
    }
}
</code></pre>
<ul>
<li>Spring Boot는 기본 제공하므로 직접 설정은 대부분 필요 없지만 빈 스캔이 안 되었거나 트랜잭션 설정이 무시되었을 경우 점검 필요</li>
</ul>
</li>
</ol>

## 6. 결론

Lazy 필드는 컨트롤러/DTO에서 직접 접근하면 위험함
서비스 계층에서 Lazy 로딩을 끝낸 후 DTO로 변환하는 구조가 안정적
테스트 환경에서는 @Transactional, @SpringBootTest, @EnableTransactionManagement 설정 여부를 반드시 점검
즉, LazyInitializationException은 Hibernate 세션이 닫힌 상태에서 Lazy 객체에 접근하려 할 때 발생한다. 트랜잭션 안에서 Lazy 로딩을 마무리하자!

---
참고 [https://stackoverflow.com/questions/54736634/lazyinitializationexception-even-with-transactional]