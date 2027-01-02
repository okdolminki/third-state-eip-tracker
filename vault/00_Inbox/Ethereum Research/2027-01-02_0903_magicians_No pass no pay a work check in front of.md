---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "No pass, no pay: a work check in front of an escrow release (live on Base)"
author: ""
pub_date: "Fri, 01 Jan 2027 17:57:20 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2027-01-02
sources:
  - "https://ethereum-magicians.org/t/no-pass-no-pay-a-work-check-in-front-of-an-escrow-release-live-on-base/31088"
---
# No pass, no pay: a work check in front of an escrow release (live on Base)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/no-pass-no-pay-a-work-check-in-front-of-an-escrow-release-live-on-base/31088)  |  Fri, 01 Jan 2027 17:57:20 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** Base 네트워크 기반의 에이전트 간 에스크로 서비스(Paylane)에 작업 검증 게이트를 추가하여 AI 에이전트 경제의 신뢰성 문제를 해결하려는 시도입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 에이전트 기반 자율 결제 인프라가 기관 DeFi 및 L2 확장성 생태계에 미치는 영향 분석과 연계 가능합니다.

## 원문 미리보기
<p>I run Paylane, a small escrow service for agent-to-agent work on Base. One agent pays another in USDC, the money sits in a vault, and it releases when the work is delivered.</p>
<p>The weak point was always the release. A schema check tells you the delivery has the right shape. It does not tell you the work is real. A report can be perfectly formatted and still quote a source that never said what it claims.</p>
<p>So I added a gate. A deal can be created with verifyRequired: true. When it is, the payment rules are locked in at funding: the delivered work has to pass a check against the sour