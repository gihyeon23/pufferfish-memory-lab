# 18. KM1 메모리 과다 원인 조사 (2026-11-24~, 이슈 #58)

## 요약 (2026-12-03)

| 질문 | 답 | 근거 |
|---|---|---|
| 코드가 논문과 달라서인가? | 아님. kill·puff는 논문 Alg.1 그대로 | 2절, K6T 첫 kill이 Alg.1 조건 그대로 |
| 왜 KM1이 노드 50%까지? | PR이 초반에 메모리를 덜 원해 puff를 덜 가져감 → KM1이 첫 kill 전 이미 37~44%, kill 뒤 더 받음 | 1·2·5·6절 |
| PR이 먼저 출발하면? | PR 증가 모양 그대로, KM1 오히려 14.5~14.7GB | I120 2회 |
| 제출 간격을 크게 하면? | 경쟁이 줄 뿐 KM1은 단독 수요(약 14GB) | I240 |
| KM을 오래 누르면(OCM 유지 6분)? | Spark가 executor를 버림 (heartbeat 120초 초과) | K6, KGC |
| heartbeat는 왜 끊기나? | suspend(1% CPU) + swap 중 GC가 2분 넘게 안 끝남. 논문 p.261 가정과 다름 | KGC GC 로그 |
| heartbeat 600초면? | executor 유지, 그래도 KM1 13.9GB | K6T |

- **추측**: 논문 KM1이 23%에 묶인 건 논문 PR이 초반에 빠르게 커져(375초 노드 44%) puff를 먼저 가져갔기 때문. 우리 PR은 단독·먼저 출발 모두 초반 증가가 느림 → 워크로드 실행 차이 (논문에 Spark 버전·executor 코어 수 명시 없음, 확인 불가)
- 진단 실험(K6·KGC·K6T)은 각 1회, I120 2회, I240 1회

## 목적

11-20 랩미팅 피드백 "KM1이 너무 많이 쓴다". 논문 KM1 최대 약 28GB(노드 23%, 수요의 약 46%) vs 우리 G-2 13.5~14.2GB(노드 48~51%, 단독 수요 거의 전부).

## 방법 (단계)

1. 기존 로그 집계 (G2-r1~r4, G3-r1) — `setup/km1-timeline.py`
2. 코드 읽기: kill 뒤 회수 메모리 배분, EJF
3. 판단 로그만 추가한 빌드로 G-2 1회
4. 조건 하나씩 바꿔 실행 (2~3 결과 보고 사용자 결정)
5. 재현 3회 → `common/lab-meetings/2026-11-27/` 정리

## 1. 기존 로그 집계 [실측]

| 회차 | 첫 kill (대상) | KM1 limit @첫 kill | 첫 kill 뒤 300초 puff: KM1 / PR | KM1 suspend |
|---|---|---|---|---|
| G2-r1 | 289s, 18% (KM2) | 10.1GB | +5.7 / +1.0GB | 115s |
| G2-r2 | 288s, 18% (KM2) | 10.3GB | +5.6 / +0.9GB | 109s |
| G2-r3 | 288s, 16% (KM2) | 10.7GB | +4.4 / +1.8GB | 126s |
| G2-r4 | 239s, 15% (KM2) | 10.0GB | +4.8 / +1.9GB | 64s |
| G3-r1 | 293s, 18% (KM2) | 10.2GB | +4.8 / +1.9GB | 137s |

- 5회 모두: 첫 kill(KM2) **0.4~0.9초 뒤** KM1이 약 +3.7GB 한 번에 puff (예 G2-r1 17:36:11.313 kill → 17:36:11.716 10088→13911MB)
- 그때 PR은 RUNNING(OCM 아님) → puff 대상 아님. 풀린 메모리를 KM1이 가져감
- KM1 suspend는 초반 1~2분뿐, 이후 RUNNING. 논문은 "container-2 and 3 suppressed at the beginning" [p.265], 첫 kill 약 600초(우리 약 290초)
- **추측**: 첫 kill이 이르고, 그 직후 OCM인 것이 KM1뿐이라 KM1이 단독 수요만큼 커짐. 논문은 KM이 kill 전까지 오래 억눌려 23%에 머문 것으로 보임 → 2단계(코드)에서 확인

## 2. 첫 kill이 일어나는 경로 [실측 + 코드]

- 논문 Alg.1 [p.264]: C = OCM 컨테이너 집합(우선순위 순, 2분 동안 OCM 아니면 C에서 빠짐 [p.264]). `A ≥ M`이고 **C의 첫 번째**가 OCM → C의 마지막 kill
- 코드: C의 첫 app(`swappingContainer.get(0)`)이 OCM이면 kill (`NodeMemoryManager.java:276-301` + `setup/patches/alg1-kill.diff`) → **논문 글자 그대로와 같음**
- 5회 모두 같은 순서 (nm.log):

| 회차 | 노드 꽉 참 | PR 마지막 OCM | PR이 C에서 빠짐 = 첫 kill(KM2) |
|---|---|---|---|
| G2-r1 | 17:34:51 | 17:33:44 | 17:36:07.512 (같은 ms) |
| G2-r2 | 08:58:23 | 08:57:06 | 08:59:25.766 |
| G2-r3 | 09:26:01 | 09:25:11 | 09:27:25.260 |
| G2-r4 | 09:56:15 | 09:54:00 | 09:56:43.682 |
| G3-r1 | 11:33:56 | 11:33:21 | 11:35:30.928 |

- 흐름: PR이 OCM 아님(사용 7.4GB < limit 7.9GB, 약 6분 정체) → 2분 뒤 C에서 빠짐 → C 첫 번째 = KM1(OCM) → KM2 kill → 풀린 메모리 KM1 puff
- PR 증가 모양 차이 (노드 대비):

| | 400초쯤 PR 사용 | 단독 수요 |
|---|---|---|
| 논문 (그래프 읽기) | 39GB / 120 = 33%, puff 계속 (53GB) | 약 60GB (50%) |
| 우리 G2-r1 | 7.4GB / 28 = 26%, 17:34~17:40 정체 | 14GB (50%) |
| 우리 단독 PR (G1b) | 약 8GB에서 정체, 수요의 대부분은 후반(60% 시점 이후) | — |

- KM 단독(G1b)은 시작 3.4분에 12.3GB(수요 90%) — 앞쪽에 몰림
- **추측**: 논문 PR은 앞쪽에서 계속 OCM이라 C 첫 번째를 지키고, puff를 먼저 받아 KM1이 23%에 막힘. 우리 PR은 수요가 뒤쪽에 몰려 초반에 C에서 빠지고, 그 자리를 KM1이 차지 → kill·puff가 KM1 쪽으로 감. 코드 동작은 논문 Alg.1과 같고, **차이는 PR의 메모리 증가 모양(워크로드)**
- 3단계(판단 로그 추가 빌드)는 불필요 — C 출입(`add swapping container`, `is removed`)이 이미 nm.log에 있음

## 3. K6 — OCM 유지 6분 진단 1회 (2026-11-24, `runs/18/K6-r1/`)

- 조건: G-2 + `SWAP_KEEP_TIME` 59 → 179 (2분 → 6분). 논문 값 아님, **원인 확인용**. 이 값은 shrink 대기에도 쓰임
- 방법: `~/legacy/setup/K/NodeMemoryManager.java`(D 복사 + 한 줄) + `C/ContainerImpl.java`로 `patch-nm-timing.sh` → NM 재시작 → `fig6a.sh 0`. 끝난 뒤 D+C jar로 복구함

| | G-2 (5회) | K6-r1 |
|---|---|---|
| KM1 첫 executor 최대 limit | 13.9~15.8GB | **10.5GB** (첫 kill 뒤 puff 없음) |
| 첫 executor 종료 | 239~293초, NMM kill(KM2) | 약 370초, **Spark heartbeat 시간 초과**(KM1·KM2 둘 다) |
| 끝난 executor 수 (KM1 / KM2) | 0 / 2~3 | 4 / 5 |
| heartbeat 시간 초과 / NMM kill | 0 / 2~3 | 10 / 4 |
| 실행 초 PR / KM1 / KM2 | 약 1634 / 665~747 / 약 1490 | 1644 / **1915** / 2234 |

- PR이 C 맨 앞에 남자 첫 kill 뒤 KM1이 몰아서 커지는 일은 없어짐 → 2단계 경로 확인
- 하지만 KM이 오래 suspend(cpu 0번, quota 1000)되어 약 155초 동안 heartbeat를 못 보내 Spark가 executor를 버림 (`fig6a-km1.log` "Executor heartbeat timed out after 157576 ms")
- 첫 kill 전에도 KM1은 약 10GB(노드 36%)까지 큼. 논문 400초 KM1은 23%
- **추측**
  - KM1 과다 = (a) 초반 puff에서 이미 36% + (b) 첫 kill 뒤 몰아받기. K6는 (b)만 없앰
  - 논문 KM은 오래 억눌려도 executor가 안 죽음 → suspend 방식이나 Spark timeout 설정이 우리와 다를 가능성

## 4. 근거 보강 (논문·외부, 2026-12-03)

| 항목 | 근거 | 우리 |
|---|---|---|
| suspend 중 heartbeat | 논문 [p.261]: CPU 1%·CPU 0만으로도 heartbeat 스레드(3~5초 주기)가 살아 있어 스케줄러가 task를 죽었다고 보지 않음 (실험으로 확인했다고 서술) | K6: suspend(quota 1000, cpu 0) 약 2분 반 → "no recent heartbeats: 157576 ms exceeds timeout 120000 ms" (`runs/18/K6-r1/fig6a-km1.log`). 그동안 mem 10.5GB = limit, swap 260→300MB 증가 |
| Spark timeout 기본값 | 우리 driver 로그의 `timeout 120000 ms` (Spark 2.0.1 문서 페이지는 404로 확인 못함) | 120초 |
| cgroup CPU 제한 + JVM 정지 | LinkedIn Engineering 2016 ([링크](https://www.linkedin.com/blog/engineering/archive/application-pauses-when-running-jvm-inside-linux-control-groups)): CFS quota를 GC 다중 스레드가 빨리 소진 → 남은 주기 동안 앱 전체 정지. GC 로그상 0.12초 정지가 실제 약 3초 정지 | executor 힙 `-Xmx16384m`(limit보다 큼, 논문 [p.260] 설계), 1% CPU |
| PR 메모리 증가 모양 | 논문 [p.260]: JVM lazy 할당 → 사용량이 작은 값에서 천천히 증가. Fig 2: 같은 PR이라도 executor마다 사용량 크게 다름 | 우리 PR 초반 약 8GB 정체 |
| PR 캐시 시점 | Spark 2.0.1 `SparkPageRank.scala` ([원본](https://raw.githubusercontent.com/apache/spark/v2.0.1/examples/src/main/scala/org/apache/spark/examples/SparkPageRank.scala)): `links = ...distinct().groupByKey().cache()`, action은 마지막 `ranks.collect()` 하나 → links는 그 job 안에서 파티션별로 계산되며 캐시에 쌓임 | 1코어 → 파티션을 하나씩 처리 (**추측**: 그래서 PR 메모리가 천천히 늘어남) |

- **추측**: 논문 환경에선 1% CPU로도 heartbeat가 유지됐지만, 우리는 swap 중인 16GB 힙 JVM이 1% CPU에 묶이며 GC 등 JVM 전체 정지가 120초를 넘긴 것으로 보임 (LinkedIn 사례와 같은 방향). GC 로그가 없어 직접 확인은 못함

## 5. K6T — K6 + `spark.network.timeout` 600초 1회 (2026-12-03, `runs/18/K6T-r1/`)

- 방법: K6과 같은 jar + `SPARK_EXTRA="--conf spark.network.timeout=600s" bash fig6a.sh 0`. 끝난 뒤 D+C jar로 복구함

| | G-2 (5회) | K6-r1 | K6T-r1 |
|---|---|---|---|
| heartbeat 시간 초과 | 0 | 10 | **0** |
| KM1 executor 수 | 1 | 5 | **1** |
| 첫 kill | 239~293초, PR이 C에서 빠질 때 | (heartbeat로 먼저 죽음) | 370초(19%), **PR이 C 첫 번째이고 OCM일 때** (논문 Alg.1 그대로) |
| KM1 limit @첫 kill | 10.0~10.7GB | 10.5GB | 10.4GB |
| 첫 kill 뒤 300초 puff KM1 / PR | +4.4~5.7 / +0.9~1.9GB | — | +3.9 / +3.1GB |
| KM1 최대 크기 | 13.5~14.2GB | 14.1GB(여러 executor 합 아님, 최대값) | **13.9GB (노드 50%)** |
| 실행 초 PR / KM1 / KM2 | 약 1634 / 665~747 / 약 1490 | 1644 / 1915 / 2234 | 1662 / 816 / 1937 |

- KM1은 suspend 약 3분(11:18~11:21, swap 200→347MB)에도 executor가 살아남음 → K6의 heartbeat 시간 초과는 Spark 120초 제한 때문
- **정정**: K6에서 KM1이 작았던 건 executor가 죽어서였음. OCM 유지시간을 늘려도 KM1은 여전히 노드 50%까지 큼
  - 첫 kill 뒤 PR이 먼저 puff를 받지만, Alg.1 backoff(ϕ/Nc)로 KM1도 받음 → KM1 +3.9GB
- **추측**: KM1 과다의 주된 몫은 (a) 첫 kill 전 초반에 이미 37%까지 큰 것. 이는 우리 PR이 초반에 OCM이 적어 puff를 덜 가져가기 때문 (2·4절)

## 6. 연속 실행 (2026-12-03 13:26~, VM `~/hibench-logs/step18-run.sh`)

순서: I120-r1 → KGC-r1 → I240-r1 → I120-r2. jar는 I = D+C(본 조건), KGC = K+C

### I120-r1 — KM 제출 120초 간격 (PR이 120초 먼저 출발), `runs/18/I120-r1/`

| | G-2 (간격 0, 5회) | I120-r1 |
|---|---|---|
| PR 사용량 (시작 후 약 4분) | 약 7.4GB | 7.2GB (같은 모양) |
| 첫 kill | 239~293초, KM2 | 339초(21%), KM2 |
| KM1 limit @첫 kill | 10.0~10.7GB | **12.4GB** |
| KM1 최대 크기 | 13.5~14.2GB | **14.7GB (노드 52%)** |
| heartbeat 시간 초과 | 0 | 0 |
| 실행 초 PR / KM1 / KM2 | 약 1634 / 665~747 / 약 1490 | 1595 / 585 / 1286 |

- PR은 먼저 출발해도 증가 모양이 같음 (시작 후 2분 5.6GB, 4분 7.2GB) → PR 증가 속도는 경쟁과 무관한 PR 자체 성질
- 앞서 출발해도 PR이 puff를 더 가져가지 않아 KM1이 오히려 더 큼

### KGC-r1 — K6 조건 + executor GC 로그 (`GC_LOG=1`), `runs/18/KGC-r1/`

- heartbeat 시간 초과 2회 (KM2 executor #2·#5). 이번엔 KM1은 살아남음
- GC 로그 (`userlogs-application_…0104/container_…_00000N/stdout`, 시각은 컨테이너 기준 -0500 = KST-14h):

| executor | 마지막 GC 로그 줄 (KST) | 상태 | Spark 판정 |
|---|---|---|---|
| KM2 #2 | 13:57:34 `[Full GC` **시작 후 끝나지 않음** | quota 1000, cpu 0, swap 430~520MB (`watch.log`) | 13:59:31 "heartbeat timed out after 124949 ms" |
| KM2 #5 | 14:18:28 `[GC` 시작 후 끝나지 않음 | suspend | 14:20:31 "after 128446 ms" |

- 직전 GC도 매우 느림: young GC real 25.8초·15.7초, Full GC 12.7초 (sys > user → swap 대기)
- **결론 [실측]**: heartbeat 시간 초과 = suspend(1% CPU) + swap 중 stop-the-world GC가 2분 넘게 안 끝남. 논문 [p.261] "1% CPU로도 heartbeat 유지"는 우리 환경(Spark 2.0.1, Parallel GC, 힙 16GB)에서는 GC 중엔 성립 안 함
- 남은 차이 **추측**: 논문 환경의 GC 종류·힙 크기·swap 장치 속도가 다를 수 있음 (논문에 명시 없음)

### I240-r1 — KM 제출 240초 간격, `runs/18/I240-r1/`

| | G-2 | I120-r1 | I240-r1 |
|---|---|---|---|
| 첫 stop ballooning (노드 꽉 참) | — | 324초 | **1162초** |
| kill 수 (첫 kill) | 2~3 (15~18%) | 2 (21%) | **1 (72%)** |
| KM1 최대 크기 | 13.5~14.2GB | 14.7GB | 14.1GB |
| 실행 초 PR / KM1 / KM2 | 약 1634 / 665~747 / 약 1490 | 1595 / 585 / 1286 | 1580 / 591 / 1279 |

- 240초 간격이면 KM1이 노드가 차기 전에 다 커서 끝남(591초) → 경쟁 자체가 적음. KM1 크기는 그대로 단독 수요(약 14GB)
- 간격을 바꿔도 KM1은 늘 단독 수요만큼 큼 → 우리 KM1이 논문처럼 눌리지 않는 건 제출 시각 때문이 아님

### I120-r2 — I120 반복, `runs/18/I120-r2/`

- 첫 kill 327초(20%, KM2), kill 2. KM1 limit @첫 kill 11.9GB, 최대 14.5GB, 실행 583초. heartbeat 시간 초과 0
- I120-r1과 같은 결과 (KM1 14.7 → 14.5GB). `fig6a-metrics.py`는 이 로그에 "stop ballooning" 줄이 없어 오류 → 직접 집계
