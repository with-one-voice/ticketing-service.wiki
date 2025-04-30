<h2>1. 문제 상황</h2>
<ul>
<li>서비스 계층에서 Session 엔티티를 조회한 후, 연관된 Show 엔티티에 접근하려는 시점에LazyInitializationException 예외가 발생.</li>
</ul>
<pre><code class="language-jsx">**@Transactional
public SessionDetailResponseDto getSessionDetail(UUID sessionId) {
    Session session = sessionRepository.findById(sessionId).orElseThrow();

    // 트랜잭션이 종료된 상태에서 Lazy 객체에 접근 → 예외 발생
    session.getShow().getId(); 
}**
</code></pre>
<h2>2. 원인 분석</h2>
<ol>
<li>
<p>Hibernate의 지연로딩(Lazy Loading)</p>
<pre><code class="language-jsx">@Entity
class Session {
    @ManyToOne(fetch = FetchType.LAZY)
    private Show show;
}
</code></pre>
<ul>
<li>엔티티 관계에 fetch = FetchType.LAZY로 설정되어 있으면, 실제 연관 엔티티는 <strong>프록시 객체</strong>로만 주입됨.</li>
<li>해당 연관 객체(Show)에 접근하는 순간에 Hibernate는 <strong>DB에서 실제 데이터를 조회</strong>하려 함.</li>
</ul>
</li>
<li>
<p>트랜잭션 종료 시점과 LAZY 초기화 시점의 충돌</p>
<ul>
<li>Hibernate가 데이터를 가져오려면 영속성 컨텍스트(Session)가 <strong>열려 있어야 함</strong>.</li>
<li>트랜잭션이 끝난 후 Lazy 필드에 접근하면 이미 세션이 닫혀서 <strong>DB 조회 불가 → 예외 발생</strong>.</li>
</ul>
</li>
<li>
<p>발생한 맥락</p>
</li>
</ol>
<ul>
<li>sessionRepository.findById() 호출 → Session 객체 조회</li>
<li>연관된 Show는 Lazy 로딩이라 프록시 상태</li>
<li>이후 트랜잭션 없이 session.getShow() 접근 시 → 예외 발생</li>
</ul>
<h2>3. 해결 방안</h2>
<ol>
<li>서비스 계층에 @Transactional(readOnly = true) 적용</li>
</ol>
<pre><code class="language-java">@Override
@Transactional(readOnly = true)
public SessionDetailResponseDto getSessionDetail(UUID sessionId) {
    Session session = sessionRepository.findById(sessionId).orElseThrow();
    session.getShow().getId(); // 트랜잭션 안이므로 Lazy 로딩 OK
}
</code></pre>
<ul>
<li>트랜잭션 내에서 Lazy 객체 접근 → Hibernate 세션 유지</li>
<li>조회 작업은 readOnly를 설정해 성능 최적화 가능</li>
</ul>
<h2>4. 왜 환경이 바뀌면 Lazy 예외가 발생하나?</h2>
<ul>
<li>
<p>개발 환경에 따라 예외 여부가 달라질 수 있음</p>
</li>
<li>
<p>트랜잭션 설정, 자동 구성 여부(Spring Boot), @Transactional 적용 위치 등의 차이로 인해</p>
<p>LazyInitializationException이 <strong>한쪽 환경에선 발생하고, 다른 쪽에선 발생하지 않을 수 있음</strong></p>
</li>
<li>
<p>가능한 원인들</p>
</li>
</ul>

원인 | 설명
-- | --
@Transactional 어노테이션이 적용되지 않음 | 환경에 따라 자동 설정이 되거나 누락됐을 수 있음
테스트 도구의 설정 차이 | 테스트 실행 방식에 따라서 트랜잭션 컨텍스트가 다르게 적용될 수 있음
IDE or 빌드툴 차이 | gradle 설정 등에서 proxyTargetClass, AOP 설정 누락 가능성
JPA 설정 또는 자동 설정 차이 | @EnableTransactionManagement 누락, 또는 @SpringBootApplication(scanBasePackages = ...)이 누락돼서 제대로 스캔 안 되는 경우


<h2>5. 추가 해결 방안</h2>
<ol>
<li>
<p>Repository에서 Fetch Join 사용</p>
<ul>
<li>Lazy 필드 → 즉시 로딩으로 전환됨</li>
<li>성능 향상, 예외 발생 줄음</li>
</ul>
</li>
<li>
<p>EntityGraph 사용</p>
<pre><code class="language-jsx">@EntityGraph(attributePaths = {&quot;show&quot;})
Optional&lt;Session&gt; findById(UUID id);
</code></pre>
<ul>
<li>선언적으로 특정 연관 엔티티를 미리 로딩</li>
</ul>
</li>
<li>
<p>DTO Projection (JPA 쿼리에서 바로 DTO 생성)</p>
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
<h2>4. 결론</h2>
<ul>
<li>Lazy 필드는 컨트롤러/DTO에서 직접 접근하면 위험함</li>
<li><strong>서비스 계층에서 Lazy 로딩을 끝낸 후 DTO로 변환</strong>하는 구조가 안정적</li>
<li>테스트 환경에서는 @Transactional, @SpringBootTest, @EnableTransactionManagement 설정 여부를 반드시 점검</li>
<li>즉, LazyInitializationException은 Hibernate 세션이 닫힌 상태에서 Lazy 객체에 접근하려 할 때 발생한다. 트랜잭션 안에서 Lazy 로딩을 마무리하자!</li>
</ul>
<p>-참고</p>
<p><a href="https://stackoverflow.com/questions/54736634/lazyinitializationexception-even-with-transactional">https://stackoverflow.com/questions/54736634/lazyinitializationexception-even-with-transactional</a></p>
<!-- notionvc: 14da7c4e-16bb-4f67-98a0-2029631a313b -->