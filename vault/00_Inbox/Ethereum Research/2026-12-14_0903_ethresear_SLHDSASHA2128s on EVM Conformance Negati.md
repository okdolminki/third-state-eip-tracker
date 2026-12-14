---
source: "Ethereum Research"
source_type: research
title: "SLH-DSA-SHA2-128s on EVM: Conformance Negative Vectors and a Reproducible Differential Benchmark (Pure Solidity, Circle Arc, and Draft EIP-8538"
author: ""
pub_date: "Sun, 13 Dec 2026 16:19:20 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-14
sources:
  - "https://ethresear.ch/t/slh-dsa-sha2-128s-on-evm-conformance-negative-vectors-and-a-reproducible-differential-benchmark-pure-solidity-circle-arc-and-draft-eip-8538/26423"
---
# SLH-DSA-SHA2-128s on EVM: Conformance Negative Vectors and a Reproducible Differential Benchmark (Pure Solidity, Circle Arc, and Draft EIP-8538

> 출처: [Ethereum Research](https://ethresear.ch/t/slh-dsa-sha2-128s-on-evm-conformance-negative-vectors-and-a-reproducible-differential-benchmark-pure-solidity-circle-arc-and-draft-eip-8538/26423)  |  Sun, 13 Dec 2026 16:19:20 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EVM 상의 SLH-DSA-SHA2-128s 검증에 관한 순수 솔리디티 및 프리컴파일(EIP-8538) 벤치마크 구현체와 테스트 벡터 연구입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 향후 양자 저항성 보안 업그레이드 관점에서 기관 DeFi 및 L2 인프라에 중장기적 영향을 미칠 수 있습니다.

## 원문 미리보기
<p><strong>Status &amp; Disclosure:</strong> <code>glaux-eth/slh-dsa-verifier</code> (<code>v0.1.0</code>) and <code>glaux-eth/fips205-evm-bench</code> are unaudited, open-source reference implementations. Testnet deployments are for benchmarking and verification only and must not secure real funds prior to an independent cryptographic audit.</p>
<h2><a name="p-63370-why-a-shared-conformance-corpus-matters-before-precompiles-ship-1" class="anchor" href="https://ethresear.ch#p-63370-why-a-shared-conformance-corpus-matters-before-precompiles-ship-1" aria-label="Heading link"></a>Why a Shared Con