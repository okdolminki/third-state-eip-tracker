---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8530: Post-Quantum Consensus Signatures"
author: ""
pub_date: "Thu, 03 Dec 2026 13:46:37 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-04
sources:
  - "https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592"
---
# EIP-8530: Post-Quantum Consensus Signatures

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592)  |  Thu, 03 Dec 2026 13:46:37 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 이더리움 합의 레이어의 BLS 서명 방식을 양자 저항성을 지닌 XMSS 및 STARK 증명 기반으로 대체하는 EIP-8530이 제안되었습니다.

**리서치 앵글:** 이더리움의 양자 보안 전환은 Lido, Ether.fi 등 LST/LRT 및 전체 컨센서스 레이어 인프라에 구조적 변화를 가져올 수 있는 중대한 사안입니다.

## 원문 미리보기
<p>This EIP replaces the Boneh-Lynn-Shacham (BLS) signature scheme with the eXtended Merkle Signature Scheme (XMSS) for consensus signatures. XMSS is a hash-based signature scheme that is believed to be post-quantum secure. Because XMSS has no native aggregation, scalable transparent argument of knowledge (STARK) proofs replace aggregate signatures. Before the fork, validators and builders submit their XMSS keys through EIP-8483 post-quantum material registration. At the fork, those that registered switch to their XMSS keys, and those that did not are exited.</p>
<aside class="onebox allowlist