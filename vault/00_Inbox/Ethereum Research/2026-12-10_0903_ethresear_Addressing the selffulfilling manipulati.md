---
source: "Ethereum Research"
source_type: research
title: "Addressing the self-fulfilling manipulation attack against futarchy"
author: ""
pub_date: "Wed, 09 Dec 2026 19:01:32 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-10
sources:
  - "https://ethresear.ch/t/addressing-the-self-fulfilling-manipulation-attack-against-futarchy/26388"
---
# Addressing the self-fulfilling manipulation attack against futarchy

> 출처: [Ethereum Research](https://ethresear.ch/t/addressing-the-self-fulfilling-manipulation-attack-against-futarchy/26388)  |  Wed, 09 Dec 2026 19:01:32 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 퓨타키(Futarchy) 거버넌스 시스템에서 제안자들의 자가 실현적 조작 공격을 방어하고 시장 정확도를 개선하기 위한 대안을 분석합니다.


## 원문 미리보기
<h1><a name="p-63295-manipulation-attempts-and-their-typical-effects-1" class="anchor" href="https://ethresear.ch#p-63295-manipulation-attempts-and-their-typical-effects-1" aria-label="Heading link"></a>Manipulation Attempts and Their Typical Effects</h1>
<p>Prediction market manipulation should generally fail, and even improve market accuracy. In futarchy, proposals are evaluated and selected based on prediction market estimates of their impact on chosen metrics. Futarchy proposal creators who benefit from their proposal’s acceptance may attempt to manipulate their proposal’s “pass market,” w