---
date: 2026-12-08
roadmap_ids: [LG-8]
source: GITHUB
update_type: PROGRESS
importance: MEDIUM
link: "https://github.com/Uniswap/permit2/commit/a9f1e5cd88aa4899b027861837498353857a1f50"
note_type: unification_update
auto_generated: true
---

# [Uniswap/permit2] chore: remove Permit2Lib (#289)

> 출처: GITHUB | 2026-12-08 | 관련 항목: [[LG-8]]

## 요약
가스 재조정 후 가스 한도 부족으로 승인 오류를 일으키는 Permit2Lib을 제거했습니다.
컨트랙트에 영향을 주지 않는 불필요한 라이브러리와 관련 테스트 코드를 함께 정리했습니다.

## 시그널
가스 리프라이싱에 따른 Permit2 승인 실패 버그를 예방하고 불필요한 라이브러리 코드를 제거했습니다.

---
[원문 보기](https://github.com/Uniswap/permit2/commit/a9f1e5cd88aa4899b027861837498353857a1f50)
