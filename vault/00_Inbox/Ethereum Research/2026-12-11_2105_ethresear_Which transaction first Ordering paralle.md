---
source: "Ethereum Research"
source_type: research
title: "Which transaction first? Ordering parallel execution under EIP-7928, measured on mainnet"
author: ""
pub_date: "Fri, 11 Dec 2026 07:21:27 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-11
sources:
  - "https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399"
---
# Which transaction first? Ordering parallel execution under EIP-7928, measured on mainnet

> 출처: [Ethereum Research](https://ethresear.ch/t/which-transaction-first-ordering-parallel-execution-under-eip-7928-measured-on-mainnet/26399)  |  Fri, 11 Dec 2026 07:21:27 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-7928 기반 병렬 EVM 실행 환경에서 메인넷 데이터를 활용해 클라이언트별 트랜잭션 스케줄링 순서와 가스 추정 최적화 효율을 실측한 연구이다.

**리서치 앵글:** 병렬 트랜잭션 스케줄링 구조는 L2 확장성 개선뿐만 아니라 Uniswap 등 AMM DEX의 트랜잭션 실행 순서 및 MEV 환경에 직접적인 영향을 미친다.

## 원문 미리보기
<p>With a block-level access list every transaction of a block can start from its own pre-state, so what is left for a validator is a scheduling problem: which transaction should an idle core take next? Clients answer differently today (Reth, Geth and Besu hand out block order; Nethermind and Ethrex sort by gas limit; a Besu PR moves gas limits above 4M to the front). Two questions from earlier threads were open: how good is estimating gas used from the sender’s balance change, as Toni Wahrstätter suggested in <a href="https://ethresear.ch/t/23632">Achieving 10GigaGas/s</a>, and how large is t