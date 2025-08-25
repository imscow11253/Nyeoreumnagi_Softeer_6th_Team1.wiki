# 🌱 반경 5km 내 이웃 농작업 현황 집계 기능 (1차 구현 : 읽기 시점에 처리)

<p>현재 날씨와 작물 생육단계에 따른 추천 농작업을 반환할 때 내 농장 반경 5km 내에서 (오늘 포함) 과거 3일 동안 같은 농작업을 수행한 인원 수를 함께 반환합니다.</p>
<p>먼저 집계가 필요한 시점에 집계를 수행하는 방법으로 구현했습니다.</p>
<p>MySQL 5.7 버전부터 지원한 <strong>Spatial SQL</strong> 를 사용하기 위해 <code>Farm</code> 의 <code>latitude</code>, <code>longitude</code> 필드를 제거하고 <code>POINT</code> 데이터 타입의 <code>location</code> 필드를 추가했습니다. 해당 필드에는
<code>POINT (127.0286 37.2636)</code>  (POINT(경도, 위도)) 와 같은 형식으로 저장됩니다.</p>
<blockquote>
<p>MySQL의 GEOMETRY 데이터 타입에는 점(Point), 선(LineString), 다각형(Polygon) 등이 있습니다.
이 서비스에서는 농장의 지번 주소를 기반으로 기능을 제공하므로 점(Point) 타입을 사용했습니다.</p>
</blockquote>
<p>POINT 타입을 사용하면… 쿼리로 다 처리가 가능합니다.</p>
<h2><strong>📌</strong> 쿼리 설명</h2>
<p>2일 전, 1일 전, 오늘에 내 농장 반경 5km 내에서 같은 추천 농작업을 <b>“완료”</b>한 인원 수를 집계하는 쿼리입니다.</p>
<pre><code class="language-sql"> SELECT COUNT(DISTINCT mw.member_id) AS neighbor_count
        FROM my_work mw
        JOIN member m ON m.id = mw.member_id
        JOIN farm   f ON f.member_id = m.id AND f.location IS NOT NULL
        WHERE mw.recommended_work_id = :workId
          -- KST 기준: 그제 00:00 &lt;= start_time &lt; 내일 00:00
          AND mw.start_time &gt;= DATE(NOW()) - INTERVAL 2 DAY
          AND mw.start_time &lt;  DATE(NOW()) + INTERVAL 1 DAY
          AND mw.work_status = 'COMPLETED'
          AND ST_Distance_Sphere(
                ST_SRID(f.location, 4326),
                (SELECT ST_SRID(location, 4326) FROM farm WHERE member_id = :memberId)
              ) &lt;= 5000
          AND mw.member_id &lt;&gt; :memberId
</code></pre>
<p><code>myWork</code> 레코드의 farm 위치 (즉 농작업을 수행한 농장의 위치) 와 추천 농작업 목록 조회를 요청한 사용자의 거리를 측정하는 부분입니다.</p>
<pre><code class="language-sql"> ST_Distance_Sphere(
    ST_SRID(f.location, 4326),
    (SELECT ST_SRID(location, 4326) FROM farm WHERE member_id = :memberId)
  ) &lt;= 5000
</code></pre>
<ul>
<li><strong>ST_DISTANCE_SPHERE(point(lon1, lat1), point(lon2, lat2))</strong> : 두 지점 사이의 거리를 구하는 데 사용합니다. 구의 표면을 이용하여 두 지점 사이의 최단 거리를 계산하고 이를 미터로 환산해줍니다.</li>
<li><strong>ST_SRID(geometry_object, srid_number)</strong> : POINT 객체의 SRID(좌표계 종류) 넘버를 <strong>4326</strong>으로 명시합니다.
<ul>
<li>거리 계산을 할 때 위경도 좌표계가 정확해야합니다.</li>
</ul>
</li>
<li>이 결과가 5000 (== 5km) 이내인 레코드를 가져옵니다.</li>
</ul>
<h2><strong>📌</strong> 문제</h2>
<p>날짜, workId 가 일치하는 전국의 모든 myWork를 조회하면서 5km 이내인지 확인하는 과정이 필요합니다. 거리를 구하는 연산은 비용이 상대적으로 많이 들기 때문에 줄일 필요가 있습니다.</p>
<h2>🚀 k6 부하 테스트 결과 📊</h2>
<h3>HTTP Metrics</h3>

메트릭 (Metric) | 평균 (avg) | 최소 (min) | 중앙값 (med) | 최대 (max) | p(90) | p(95)
-- | -- | -- | -- | -- | -- | --
http_req_duration | 145.27ms | 20.86ms | 60.17ms | 3.04s | 297.5ms | 540.68ms


<h3>Network Metrics</h3>

메트릭 (Metric) | 총량 | 전송률
-- | -- | --
data_received | 6.0 MB | 99 kB/s
data_sent | 1.4 MB | 23 kB/s


<!-- notionvc: 53828e18-1732-4865-a1a4-4f1a5e700b42 -->