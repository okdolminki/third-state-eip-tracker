---
source: "Ethereum Research"
source_type: research
title: "Zero-DKG Hash-Only Post-Quantum Threshold Quorums on Today's EVM (4.69M gas, t*=5 break-even)"
author: ""
pub_date: "Thu, 17 Dec 2026 19:33:01 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-18
sources:
  - "https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464"
---
# Zero-DKG Hash-Only Post-Quantum Threshold Quorums on Today's EVM (4.69M gas, t*=5 break-even)

> 출처: [Ethereum Research](https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464)  |  Thu, 17 Dec 2026 19:33:01 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** EVM 하드포크나 DKG 없이 순수 FIPS 205 SLH-DSA 서명 기반의 재귀적 STARK 쿼럼 검증기를 구현하여 가스 비용 4.69M으로 온체인 포스트 퀀텀 임계값 서명을 달성했습니다.

**리서치 앵글:** 기관 DeFi 도입 및 LST/LRT 구조에서 포스트 퀀텀 보안과 계정 추상화(EIP-7702) 연계 검증에 즉각적인 시사점을 제공합니다.

## 원문 미리보기
<p>Can an Ethereum smart contract accept an action approved by a threshold of independent stateless hash-based signing keys in a single transaction, without distributed key generation (DKG), pairings, or an EVM hard fork?</p>
<p>I implemented and measured a transparent recursive STARK quorum verifier (<a href="https://github.com/glaux-eth/pq-stark-prover/tree/main/quorum" rel="noopener nofollow ugc"><code>glaux-eth/pq-stark-prover/quorum</code></a>) over Pure <a href="https://csrc.nist.gov/pubs/fips/205/final" rel="noopener nofollow ugc">FIPS 205 <code>SLH-DSA-SHA2-128s</code></a> signatures. 