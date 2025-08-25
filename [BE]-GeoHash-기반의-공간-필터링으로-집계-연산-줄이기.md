# 🌱 [BE] GeoHash 기반의 공간 필터링으로 집계 연산 줄이기
<p>추천 농작업을 조회하는 시점에서 주변 농작업 수행 인원을 집계하게 되면 같은 농작업을 수행한 모든 <code>Farm</code> 과 요청한 농장과의 거리를 측정해야하는 문제가 있었습니다.</p>
&nbsp;
<p>이를 개선하고자 농작업 상태를 <b>“완료”</b>로 변경할 때 스프링 이벤트를 발행해서 팩트 테이블 성의 <code>WorkActivityFact</code> 테이블에 기록하고, 추천 농작업을 조회할 때는 사용자 농장 주변 5km 로 예상되는 <code>WorkActivityFact</code> 레코드들만 거리 계산 연산을 할 수 있도록 연산 횟수를 줄였습니다.</p>

<p><code>WorkActivityFact</code> 테이블은  <code>day</code> (농작업 완료 일자) , <code>member_id</code> , <code>tile</code> (GeoHash 5자리), <code>work_id</code> 순의 복합키로 구성돼 있습니다.</p>
&nbsp;
<p>그렇다면 사용자 농장 주변 5km 로 예상되는 레코드들은 어떻게 빠르게 불러올 수 있을까요?</p>
&nbsp;
<h2>📌 GeoHash</h2>

<p>위도와 경도를 짧은 문자열로 변환하는 지오코딩 시스템입니다. 문자열의 길이에 따라 정확도가 달라지며, 문자열이 길수록 더 정밀한 위치를 나타냅니다.</p>
<p>가장 큰 특징은 주변 격자들은 서로 비슷한 prefix를 가진다는 점입니다. 예를 들어, <code>ezs42</code>와 <code>ezs43</code>은 서로 가까운 위치에 있습니다. 저는 이 특징을 이용해서 성능을 개선했습니다.</p>
&nbsp;
<h2>📌 농작업 상태 변경 시 <code>WorkActivityFact</code> 기록 과정</h2>
<p>사용자가 농작업 상태를 변경하면 이벤트를 발행하면서 아래의 인자들을 전달합니다. (이벤트에 관한 상세 내용은 다른 페이지에서 다루겠습니다.)</p>
<ul>
<li>memberId</li>
<li>workId</li>
<li>latitude (위도)</li>
<li>longitude (경도)</li>
<li>workStatus (<code>COMPLETED</code> / <code>INCOMPLETED</code>)</li>
</ul>

&nbsp;

<h3>1. 위경도로 GeoHash 생성</h3>
<pre><code class="language-java">String geohash = GeoHash.withCharacterPrecision(
                event.latitude(),
                event.longitude(),
                5 // geohash-5 for ~5km precision
        ).toBase32();
</code></pre>
<p>정밀도 5 (문자열 5자리)의 geohash 문자열이 생성됩니다.</p>
<p>정밀도 5는 대략 4.9 km x 4.9 km 격자로 5km 반경을 커버하기에 가장 적절한 정밀도라고 판단했습니다.</p>

&nbsp;
<h3>2. 레코드 UPSERT</h3>
<p>농작업을 완료로 변경했다가 다시 미완료로 변경할 수 있습니다. 따라서 <code>WorkActivityFact</code> 에서 <strong>COMPLETED</strong> 상태인 레코드만 집계해야 합니다. 이를 위해 키 중복 레코드가 있을 경우 workStatus만 업데이트할 수 있는 UPSERT로 수행했습니다.</p>
<blockquote>
<p>MySQL이므로 <code>ON DUPLICATE KEY UPDATE</code> 구문을 사용하여 UPSERT를 수행할 수 있었습니다.</p>
</blockquote>

&nbsp;

<h2>📌 추천 농작업 조회 시 <code>WorkActivityFact</code> 레코드로 거리 계산 연산을 줄인 과정</h2>

<h3>1. 농장 위치 중심의 5km 반경을 덮는 GeoHash 목록을 구하기</h3>
<p>계산의 편의성을 위해서 5km 반경의 원을 덮는 사각형 Bbox 객체를 생성합니다. 이 객체는 <code>최고 경도</code>, <code>최고 위도</code>, <code>최저 경도</code>, <code>최저 경도</code> 값을 가지고 있습니다.</p>
<p><code>com.github.davidmoten.geo</code> 라이브러리에서 제공하는 메서드를 사용해서 Bbox 를 덮는 GeoHash 목록을 반환합니다. <strong>(최대 9개)</strong></p>
<pre><code class="language-java">new HashSet&lt;&gt;(GeoHash.coverBoundingBox(
                b.maxLat,
                b.minLon,
                b.minLat,
                b.maxLon,
                5
        ).getHashes())
</code></pre>
<h3>2. <code>WorkActivityFact</code> 에서 레코드 조회</h3>
<p>아래 조건에 만족하는 레코드를 가져옵니다.</p>
<ul>
<li><code>day</code> 값이 오늘, 어제, 그제 중 하나이고,</li>
<li>1번에서 구한 <code>tile</code> (GeoHash) 을 가지고,</li>
<li>work_status가 <code>‘COMPLETED’</code> 이고,</li>
<li>workId 가 현재 사용자가 조회하는 추천 농작업 Id와 같은 레코드</li>
</ul>
<blockquote>
<p>이때 요청하는 사용자가 등록한 레코드는 제외합니다.</p>
</blockquote>
&nbsp;
<h3>3. 실제 5km 이내 거리가 맞는지 검증</h3>
<p>아래 이미지처럼, 같은 GeoHash라도 실제로는 5km 반경을 넘어서는 경우가 있을 수 있습니다. 따라서 Harversine(하버사인) 공식을 사용해 실제 거리를 검증합니다.</p>
<p><img src="attachment:8a33e1d6-eb7b-483c-b472-ab2033673bb5:IMG_B42394D107B2-1.jpeg" alt="IMG_B42394D107B2-1.jpeg"></p>
<p>1차 구현에서는 <code>MyWork</code>에 존재하는 레코드들에 대해서 모조리 다 거리 계산을 수행했었는데, 이제는 GeoHash로 한번 필터링된 값들만 검증하면 되기 때문에 연산 횟수가 획기적으로 줄어듭니다.</p>
&nbsp;

<h3>4. 익명성 보장을 위해 3명 미만은 0으로 집계</h3>

&nbsp;
<h2>🚀 k6 부하 테스트 결과 📊</h2>
<h3>HTTP Metrics</h3>

메트릭 (Metric) | 평균 (avg) | 최소 (min) | 중앙값 (med) | 최대 (max) | p(90) | p(95)
-- | -- | -- | -- | -- | -- | --
http_req_duration | 79.8ms | 17.34ms | 44.61ms | 814.44ms | 152.02ms | 290.46ms

<h3>Execution Metrics</h3>

메트릭 (Metric) | 평균 (avg) | 최소 (min) | 중앙값 (med) | 최대 (max) | p(90) | p(95)
-- | -- | -- | -- | -- | -- | --
iteration_duration | 1.08s | 1.01s | 1.04s | 1.82s | 1.15s | 1.29s

<h3>Network Metrics</h3>

메트릭 (Metric) | 총량 | 전송률
-- | -- | --
data_received | 5.0 MB | 82 kB/s
data_sent | 1.5 MB | 25 kB/s



<p><strong>평균 요청 처리 시간(<code>http_req_duration</code>의 <code>avg</code>)</strong> 을 기준으로 성능 향상률은 <strong>약 45.07%</strong> 입니다. 👏👏</p>
