---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-TBD: Verifiable Inference and Action Gating"
author: ""
pub_date: "Tue, 08 Dec 2026 13:43:35 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-09
sources:
  - "https://ethereum-magicians.org/t/erc-tbd-verifiable-inference-and-action-gating/30687"
---
# ERC-TBD: Verifiable Inference and Action Gating

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-tbd-verifiable-inference-and-action-gating/30687)  |  Tue, 08 Dec 2026 13:43:35 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 스마트 계약이 오프체인 머신러닝 판정을 검증할 수 있는 공통 인터페이스가 부재하여 발생하는 문제를 해결하기 위한 ERC-TBD 표준 제안입니다.

**리서치 앵글:** 계정 추상화(EIP-7702 및 ERC-7579)와 에이전트 기반 오라클/에스크로 연동에 직접적인 영향을 미치는 인프라 리서치 테마입니다.

## 원문 미리보기
<p>Smart contracts are starting to use offchain ML verdicts to screen bridge withdrawals, gate <a href="https://eips.ethereum.org/EIPS/eip-7579" rel="noopener nofollow ugc">ERC-7579</a> smart account executions, settle <a href="https://eips.ethereum.org/EIPS/eip-8183" rel="noopener nofollow ugc">ERC-8183</a> agentic escrows, and back <a href="https://eips.ethereum.org/EIPS/eip-8004" rel="noopener nofollow ugc">ERC-8004</a> validation modules. Ethereum still has no shared contract interface for verifying those inferences, so every team either trusts an offchain signer or writes one-off glue for