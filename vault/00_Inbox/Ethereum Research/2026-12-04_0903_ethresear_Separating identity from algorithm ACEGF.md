---
source: "Ethereum Research"
source_type: research
title: "Separating identity from algorithm: ACE-GF and cryptographic agility for the post-quantum era"
author: ""
pub_date: "Thu, 03 Dec 2026 16:13:15 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-04
sources:
  - "https://ethresear.ch/t/separating-identity-from-algorithm-ace-gf-and-cryptographic-agility-for-the-post-quantum-era/26330"
---
# Separating identity from algorithm: ACE-GF and cryptographic agility for the post-quantum era

> 출처: [Ethereum Research](https://ethresear.ch/t/separating-identity-from-algorithm-ace-gf-and-cryptographic-agility-for-the-post-quantum-era/26330)  |  Thu, 03 Dec 2026 16:13:15 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** ACE-GF 프레임워크를 통해 암호화폐 주체(Identity)를 특정 알고리즘의 공개키와 분리하여, 포스트 퀀텀 시대에도 주소 변경 없이 알고리즘을 유연하게 전환할 수 있는 방안을 제시합니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 관점에서 포스트 퀀텀 보안과 키 관리의 연속성을 보장하는 핵심 인프라로 작용할 수 있습니다.

## 원문 미리보기
<p><strong>TL;DR</strong></p>
<p>In almost every deployed system, a cryptographic identity <em>is</em> a public key of one particular algorithm. As a result, every change of algorithm (RSA to elliptic curves, elliptic curves to post-quantum schemes, one post-quantum family to another) is also a change of identity.</p>
<p>ACE-GF (Atomic Cryptographic Entity Generative Framework) proposes a different model. An identity is a single secret root that belongs to no algorithm. Keys for any algorithm are deterministic, cryptographically isolated projections of that root. Algorithms can be added, inclu