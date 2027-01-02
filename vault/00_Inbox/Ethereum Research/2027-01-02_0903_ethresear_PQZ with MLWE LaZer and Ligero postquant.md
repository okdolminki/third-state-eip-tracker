---
source: "Ethereum Research"
source_type: research
title: "PQZ with MLWE, LaZer and Ligero: post-quantum confidential tokens and an anonymity pool for the EVM, with measured prover and verifier cost"
author: ""
pub_date: "Fri, 01 Jan 2027 16:48:57 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2027-01-02
sources:
  - "https://ethresear.ch/t/pqz-with-mlwe-lazer-and-ligero-post-quantum-confidential-tokens-and-an-anonymity-pool-for-the-evm-with-measured-prover-and-verifier-cost/26591"
---
# PQZ with MLWE, LaZer and Ligero: post-quantum confidential tokens and an anonymity pool for the EVM, with measured prover and verifier cost

> 출처: [Ethereum Research](https://ethresear.ch/t/pqz-with-mlwe-lazer-and-ligero-post-quantum-confidential-tokens-and-an-anonymity-pool-for-the-evm-with-measured-prover-and-verifier-cost/26591)  |  Fri, 01 Jan 2027 16:48:57 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 양자 컴퓨터의 위협에 대비하여 EVM 환경에서 암호화된 토큰 금액과 익명성 풀을 지원하는 포스트 퀀텀 제로지식(PQZ) ERC-20 표준 연구가 제안되었습니다.

**리서치 앵글:** 기관 DeFi 도입 및 L2 확장성 환경에서 필수적인 프라이버시 보호와 양자 보안(Post-Quantum) 전환 가능성을 시사합니다.

## 원문 미리보기
<p><strong>Status: unaudited research code.</strong> No audit of any kind has been done, and nothing of value runs on it. AI models reviewed parts of it; those reviews found real defects and are not an audit.</p>
<p>On an EVM chain every token amount is public. Today’s confidential tokens hide amounts with encryption and proofs built on discrete logarithms, and a quantum computer breaks those. A ciphertext on a chain stays there, so it can be kept now and opened later. PQZ (“post-quantum zero-knowledge”) is a confidential ERC-20-style token whose encryption, proofs and account signatures are a