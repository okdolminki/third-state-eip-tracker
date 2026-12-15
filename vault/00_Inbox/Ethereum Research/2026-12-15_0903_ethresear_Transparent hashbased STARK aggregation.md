---
source: "Ethereum Research"
source_type: research
title: "Transparent hash-based STARK aggregation for post-quantum ERC-4337 smart accounts on today's EVM (zero-dependency Rust prover + Solidity verifier)"
author: ""
pub_date: "Mon, 14 Dec 2026 22:39:57 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-15
sources:
  - "https://ethresear.ch/t/transparent-hash-based-stark-aggregation-for-post-quantum-erc-4337-smart-accounts-on-todays-evm-zero-dependency-rust-prover-solidity-verifier/26431"
---
# Transparent hash-based STARK aggregation for post-quantum ERC-4337 smart accounts on today's EVM (zero-dependency Rust prover + Solidity verifier)

> 출처: [Ethereum Research](https://ethresear.ch/t/transparent-hash-based-stark-aggregation-for-post-quantum-erc-4337-smart-accounts-on-todays-evm-zero-dependency-rust-prover-solidity-verifier/26431)  |  Mon, 14 Dec 2026 22:39:57 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 페어링 가정과 외부 프리컴파일 없이 현재 EVM(Prague/Osaka)에서 작동하는 투명한 해시 기반 STARK 애그리게이터와 ERC-4337/7579 모듈 기반 포스트퀀텀 스마트 계정 검증 구조를 제안합니다.

**리서치 앵글:** 계정 추상화(EIP-7702 및 ERC-4337)와 포스트퀀텀 보안을 결합하여 Third State의 인프라 및 지갑 보안 리서치 테마와 직접 연관됩니다.

## 원문 미리보기
<p>Most discussions around post-quantum transaction aggregation on Ethereum assume either future protocol changes (EIP-8288 in-mempool STARK aggregation, EIP-8141 frame transactions, or consensus-level PQ verification) or SNARK wrappers over pairing-friendly curves (Groth16/KZG) that reintroduce a quantum-broken trust assumption on the outer proof.</p>
<p>I wanted to see how far a completely transparent, hash-based STARK prover and EVM verifier can go on today’s EVM (Prague and Osaka) using only ERC-4337 <code>IAggregator</code> and ERC-7579 modules, with zero pairing assumptions and zero exte