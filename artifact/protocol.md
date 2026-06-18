# protocol.md — ROS Round 5 OPEN(b) 모델 밖 재현 (사전 고정, 2026-06-18)
## 가설 충돌
- H0: masking은 ROS toy 모델의 인공 산물.
- H1: "최저 미해결층이 dominant를 결정"하는 masking은 실제 시스템에서도 재현.
## 대상
실제 SQLite (Python sqlite3 모듈, libsqlite3). 기존 ROS 코드 재사용 금지.
## 층 정의 (SQLite 실제 기능에 매핑) + masking 관계
- L1 데이터 무결성: PRAGMA integrity_check (페이지/B-tree 손상)
- L2 상태/논리 일관성: 전수 SELECT 스캔, FK·제약 위반
- L3 스냅샷/복구: backup API / dump 가 손상을 전파/실패시키는가
- L4 정책/거버넌스: VACUUM·retention
- masking 주장: 저층(L1) 미해결이면 상위층(L2/L3) "검사" 결과가 무의미/거짓.
  손상 DB 위 백업은 손상을 복제하거나 죽는다 → L1이 L3을 가린다.
## 측정: dominant = 최저층에서 실제로 실패하는 진단. 항목 fix_level,dominant,observed,timestamp.
## 제거형 fix만 사용
- L1 fix: 손상 우회 = 읽을 수 있는 행만 새 DB로 재구축(.recover 유사, 정보 추가 아닌 손상 제거).
## 판정 기준 (사전 선언)
- PASS: dominant 항상 최저 미해결층 / 고층 fix가 저층 masking 못 뚫음 / 순서 섞어도 동일.
- FAIL: 고층 fix만으로 dominant 이동 / 저층 살아있는데 고층 dominant / 순서 의존성.
## 금지: false-200, claimed=observed, 반례 은폐, toy 성공의 일반화 선언.
