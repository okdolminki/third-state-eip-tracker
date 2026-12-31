---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Should an ERC-7540 claim job stop if another operator has already claimed?"
author: ""
pub_date: "Wed, 30 Dec 2026 16:57:50 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-31
sources:
  - "https://ethereum-magicians.org/t/should-an-erc-7540-claim-job-stop-if-another-operator-has-already-claimed/31043"
---
# Should an ERC-7540 claim job stop if another operator has already claimed?

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/should-an-erc-7540-claim-job-stop-if-another-operator-has-already-claimed/31043)  |  Wed, 30 Dec 2026 16:57:50 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** ERC-7540 비동기 볼트 표준에서 키퍼(keeper)의 클레임 작업 실행 조건 및 중복 실행 방지 로직에 대한 논의.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트컨트랙트 지갑 기반의 자동화/키퍼 오퍼레이션 최적화에 시사점을 줌.

## 원문 미리보기
<p>Suppose I authorize a keeper to redeem 30 shares for me. Before it runs, another operator withdraws everything I had available. A later request settles and I have 30 shares claimable again. <strong>Should the keeper still go ahead?</strong></p>
<p>I can see two different instructions a controller might give the keeper.</p>
<ul>
<li><strong>“Run this job once.”</strong> I’d expect it to proceed. A completion flag on the job is enough.</li>
<li><strong>“Stop if anyone has claimed from this position since I approved the job.”</strong> The keeper needs to detect a payment made through another r