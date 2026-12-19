---
source: "Ethereum Research"
source_type: research
title: "Pricing EIP-8563 (KECCAKF1600) for ZK-EVMs and Hegota SHAKE256-320: The 17W/4 Coupling Invariant"
author: ""
pub_date: "Fri, 18 Dec 2026 18:39:37 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-19
sources:
  - "https://ethresear.ch/t/pricing-eip-8563-keccakf1600-for-zk-evms-and-hegota-shake256-320-the-17w-4-coupling-invariant/26474"
---
# Pricing EIP-8563 (KECCAKF1600) for ZK-EVMs and Hegota SHAKE256-320: The 17W/4 Coupling Invariant

> 출처: [Ethereum Research](https://ethresear.ch/t/pricing-eip-8563-keccakf1600-for-zk-evms-and-hegota-shake256-320-the-17w-4-coupling-invariant/26474)  |  Fri, 18 Dec 2026 18:39:37 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** Vitalik Buterin 등이 제안한 EIP-8563(KECCAKF1600)의 ZK-EVM 가스 프라이싱과 Hegota 업그레이드 연관성에 대한 분석입니다.

**리서치 앵글:** Hegota 하드포크 및 ZK-EVM 최적화는 Arbitrum 등 L2 확장성과 계정 추상화 인프라에 중대한 영향을 미칩니다.

## 원문 미리보기
<h3><a name="p-63519-tldr-1" class="anchor" href="https://ethresear.ch#p-63519-tldr-1" aria-label="Heading link"></a>TL;DR</h3>
<p><a href="https://github.com/ethereum/EIPs/pull/12961" rel="noopener nofollow ugc"><code>EIP-8563</code></a> (<code>KECCAKF1600</code>, <code>0x21</code>, proposed by Vitalik Buterin and Kevaundray Wedderburn) is the lone cryptographic opcode remaining PFI for Hegota after native SLH-DSA and ML-DSA precompiles defaulted to DFI in ACDE <span class="hashtag-raw">#251</span>. While native CPU benchmarks (<code>@andreolf</code>, <code>@AnkushinDaniil</code>) already con