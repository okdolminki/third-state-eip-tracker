---
source: "Ethereum Research"
source_type: research
title: "Verifying Falcon-signed validator headers on Ethereum and Base with a custom STARK verifier: design, gas measurements, recursive follow-up and staged L2 rollout"
author: ""
pub_date: "Sun, 27 Dec 2026 22:01:07 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-28
sources:
  - "https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565"
---
# Verifying Falcon-signed validator headers on Ethereum and Base with a custom STARK verifier: design, gas measurements, recursive follow-up and staged L2 rollout

> 출처: [Ethereum Research](https://ethresear.ch/t/verifying-falcon-signed-validator-headers-on-ethereum-and-base-with-a-custom-stark-verifier-design-gas-measurements-recursive-follow-up-and-staged-l2-rollout/26565)  |  Sun, 27 Dec 2026 22:01:07 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 이더리움과 Base 체인에서 커스텀 STARK 검증기를 활용해 양자 저항성을 갖춘 Falcon 검증자 헤더를 신뢰 최소화 방식으로 검증하는 브리지 설계와 가스 측정 결과가 공개되었습니다.

**리서치 앵글:** L2 확장성과 포스트 퀀텀 암호학을 결합한 브리지 설계로, 향후 기관 DeFi 및 L2 인프라 고도화 관점에서 모니터링이 필요합니다.

## 원문 미리보기
<p>Hi all,</p>
<p>We’ve been working on a post-quantum, trust-minimised bridge for Falcon testnet where Ethereum (and now Base) learns about Falcon blocks without trusting an extra committee or multisig on the EVM side. We’d love feedback from people who know STARK soundness, Falcon/lattice signatures and bridge design better than we do. Everything below is testnet / local EVM research work, unaudited, measured on local EVM (anvil) and live on Ethereum Sepolia. Please poke holes in it.</p>
<ol>
<li>What is being proved</li>
</ol>
<ul>
<li>Falcon testnet validators sign each block header with F