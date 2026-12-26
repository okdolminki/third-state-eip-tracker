---
source: "Ethereum Research"
source_type: research
title: "A DoS with no attacker: two inscription mints left X Layer 128 MB behind"
author: ""
pub_date: "Fri, 25 Dec 2026 16:01:32 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-26
sources:
  - "https://ethresear.ch/t/a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind/26545"
---
# A DoS with no attacker: two inscription mints left X Layer 128 MB behind

> 출처: [Ethereum Research](https://ethresear.ch/t/a-dos-with-no-attacker-two-inscription-mints-left-x-layer-128-mb-behind/26545)  |  Fri, 25 Dec 2026 16:01:32 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** X Layer에서 포스트 퀀텀 서명 사전 컴파일(ML-DSA-65)을 악용한 대규모 인스크립션 민팅으로 인해 L2 블록체인 데이터 처리가 지연되는 DoS 상황이 발생했습니다.

**리서치 앵글:** L2 확장성과 계정 추상화(EIP-7702) 테마와 관련하여, 향후 양자 암호 서명 및 스마트 컨트랙트 지갑 도입 시 발생할 수 있는 가스 비용 및 상태 폭증(State Bloat) 리스크를 시사합니다.

## 원문 미리보기
<p>X Layer is a rollup that posts its data to Ethereum. It has deployed two post-quantum (PQ) signature verification precompiles on mainnet, ML-DSA-65 and SLH-DSA-SHA2-128s, and plans to pair them with ERC-4337 wallets as its PQ account design. On 23 December 2026, two waves of inscription minting on X Layer (PQ20 and QINX) called the ML-DSA-65 precompile. Together they produced 49,350 calls, and traffic fell back only when the mint caps ran out. All times in this post are UTC.</p>
<p>We followed these two waves across 11,126 L2 blocks and 920 Ethereum blocks, and separately tested an ERC-4337