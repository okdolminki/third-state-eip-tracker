---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8534: Redeemable Dual Nature Token Pair"
author: ""
pub_date: "Sat, 05 Dec 2026 20:03:08 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-06
sources:
  - "https://ethereum-magicians.org/t/erc-8534-redeemable-dual-nature-token-pair/30639"
---
# ERC-8534: Redeemable Dual Nature Token Pair

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8534-redeemable-dual-nature-token-pair/30639)  |  Sat, 05 Dec 2026 20:03:08 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 개별 식별 가능한 물리적 자산과 연동된 풀을 위해 ERC-7631을 확장하여, 대체 불가능한 토큰(ERC-721)과 대체 가능한 토큰(ERC-20)의 듀얼 네이처 쌍을 에스크로를 통해 안전하게 교환 및 상환할 수 있도록 하는 ERC-8534 초안이 제안되었습니다.

**리서치 앵글:** 실물 자산(RWA) 토큰화 및 기관 DeFi 도입 관점에서 개별 물리적 자산과 온체인 유동성의 연동 구조를 개선하는 데 시사점이 있습니다.

## 원문 미리보기
<p>I’m opening this thread for feedback on a draft extension to ERC-7631 for pools backed by individually identifiable physical assets, such as graded trading cards. The core problem: a claim to a specific item shouldn’t disappear when someone transfers fungible tokens, and that item shouldn’t keep backing circulating supply while a separate claim is outstanding.</p>
<p>The proposal adds an escrow that locks one mirror ERC-721 and its corresponding ERC-20 unit, then issues a standalone ERC-721 receipt for that item. The receipt can be redeemed for physical delivery or, if the pool offers it, s