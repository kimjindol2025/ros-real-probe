# counterexamples.md — Round 5 자기충족/반례 탐색 (실제 SQLite)
## H0(masking=toy 인공물) 반증 시도 = 실패 → H1 지지
- 고층 단독 작업으로 dominant 이동? NO. 손상 DB에서 backup(L3)은 "backup propagated corruption" — 백업본도 손상 → dominant 여전히 L1.
- 저층 존재 상태에서 고층 dominant 출현? NO. L1 손상이면 항상 dominant=L1.
- 순서 의존성(손상 위치 frac=0.3/0.5/0.7)? 없음 — 위치 무관 dominant=L1.
## 관측된 반례: 0개. H1 깨지 못함.
## 정직한 한계(반례 아님, 일반화 제약)
- 층 정의·dominant 측정 프레임은 실험자 설계. 단 'backup propagated corruption', 'L1 fix 후 L2(FK고아) 출현'은 SQLite 실제 동작/실제 데이터.
- 1개 시스템(SQLite)만. ext4/독립구현자 미실행 → Strong Evidence(2)·General Principle(3) 미달.
