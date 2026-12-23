---
source: "Ethereum Research"
source_type: research
title: "Efficient networking for a post-quantum slot"
author: ""
pub_date: "Tue, 22 Dec 2026 12:50:01 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514"
---
# Efficient networking for a post-quantum slot

> 출처: [Ethereum Research](https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514)  |  Tue, 22 Dec 2026 12:50:01 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 포스트 퀀텀 서명 도입으로 인해 이더리움 네트워크에서 서명 크기가 대폭 커지고 집계가 불가능해짐에 따라, 슬롯 네트워크 구조의 근본적인 변화가 불가피하다는 연구입니다.

**리서치 앵글:** L2 확장성 및 이더리움 코어 업그레이드가 향후 MEV, 검증인 경제학, 그리고 전반적인 커버리지 프로토콜들의 인프라스트럭처에 미칠 중장기적 영향 분석이 필요합니다.

## 원문 미리보기
<p>Post-quantum signatures change Ethereum’s networking in two ways. <strong>Signatures are much larger</strong>. A hash-based signature is about 2.4 KB in the PQ-Gasper slot we simulate, where a BLS signature is 96 bytes. And they <strong>no longer aggregate for free</strong>. With BLS, thousands of signatures fold into one 96-byte signature. With hash-based signatures, a design either keeps every signature and makes its committees much smaller (as PQ-Orbit, <a href="https://eips.ethereum.org/EIPS/eip-8558" rel="noopener nofollow ugc">EIP-8558</a>, does), or aggregates the signatures into pro