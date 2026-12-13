---
source: "Ethereum Research"
source_type: research
title: "Burn-on-use payments and a verifiable AI judge for rewarding contributions"
author: ""
pub_date: "Sat, 12 Dec 2026 18:23:06 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-13
sources:
  - "https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412"
---
# Burn-on-use payments and a verifiable AI judge for rewarding contributions

> 출처: [Ethereum Research](https://ethresear.ch/t/burn-on-use-payments-and-a-verifiable-ai-judge-for-rewarding-contributions/26412)  |  Sat, 12 Dec 2026 18:23:06 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 퍼블릭 굿 자금 조달 문제를 해결하기 위해 서비스 사용 시 결제 대금을 전액 소각(Burn-on-use)하고 검증 가능한 AI 판사를 통해 기여도를 보상하는 새로운 메커니즘을 제안합니다.

**리서치 앵글:** 토큰 소각 메커니즘과 기여도 기반 민트 구조는 향후 탈중앙화 프로토콜의 인센티브 설계 및 기관 DeFi 도입 과정에서 토크노믹스 모델에 영감을 줄 수 있습니다.

## 원문 미리보기
<p>Public goods are underfunded because nobody can charge for them, and every seller has an incentive to push, lock in and build things to break. I’ve been working on a design that attacks both.</p>
<p><strong>Mechanism.</strong> Contributors to a network service (code, design, capital) receive newly minted coins in proportion to the value their contribution adds, net of harm. Contributions are committed with commit-reveal, so nobody can front-run an idea. Prices of services are set by holders. Services are paid only in that coin, and <strong>every payment is burned</strong>. Nobody receives r