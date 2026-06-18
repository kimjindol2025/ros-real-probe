# verdict.md — ROS Round 5 OPEN(b) 모델 밖 재현
## 대상: 실제 SQLite 3.46.1 (Python sqlite3, ROS toy 코드 0줄)
## 결과 (claimed≠observed, 전부 실제 실행)
- 시간축: dominant L1 → L2 (제거형 L1 fix 후) 단조 이동 [OBSERVED].
- masking 실증: 손상 DB에서 backup(L3 작업)이 손상을 복제 = L1이 L3를 가림.
  L1 fix(손상 우회 재구축) 후 backup이 clean으로 전환 = 가림이 벗겨짐 [OBSERVED].
- 새 dominant L2 = users 0행 → orders FK 고아(논리 무결성), L1(바이트 무결성)보다 추상적.
- 자기충족: 고층 단독 작업으로 dominant 이동 0, 손상 위치 무관 dominant=L1.
## 판정: PASS (사전 기준 충족)
- dominant 항상 최저 미해결층 ✅
- 고층 fix가 저층 masking 못 뚫음 ✅ (backup propagated corruption)
- 순서 섞어도 동일 ✅
## ROS 판정 규칙 적용
1개 시스템 PASS → **Evidence**. (Strong Evidence=2, Candidate General Principle=3 미달)
H0(toy 인공물) 반증, H1(실세계 masking) 지지 — 단 1 시스템.
## 최종 질문 답
좋은 수정은 실패를 제거하는가? → 아니다. L1 fix는 데이터를 '추가'하지 않고 손상을 '제거'했고, 그 결과 가려져 있던 L2(FK 고아)를 dominant로 드러냈다. 실세계에서도 후자 재현.
## 상태 갱신
masking: toy 현상 → **일반 원리 후보(Evidence 1/3)**. 2번째 독립 시스템(ext4 fsck / 독립 구현자)이 PASS면 Strong Evidence.
