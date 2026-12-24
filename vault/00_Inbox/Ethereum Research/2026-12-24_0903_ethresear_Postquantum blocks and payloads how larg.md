---
source: "Ethereum Research"
source_type: research
title: "Post-quantum blocks and payloads: how large can they get, and can home nodes keep up?"
author: ""
pub_date: "Wed, 23 Dec 2026 13:46:49 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527"
---
# Post-quantum blocks and payloads: how large can they get, and can home nodes keep up?

> 출처: [Ethereum Research](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527)  |  Wed, 23 Dec 2026 13:46:49 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 포스트 퀀텀 합의 서명 도입 시 슬롯당 노드가 수신해야 하는 데이터 크기의 증가와 홈 노드의 처리 가능성에 대한 분석입니다.

**리서치 앵글:** 이더리움의 포스트 퀀텀 업그레이드는 L1 확장성과 노드 인프라에 영향을 주어 장기적인 L2 및 스테이킹(LST/LRT) 환경에 간접적 파급효과를 미칩니다.

## 원문 미리보기
<p>Author: <a class="mention" href="https://ethresear.ch/u/cskiraly">@cskiraly</a></p>
<p>The post-quantum signatures planned for consensus are about 24 times larger than BLS signatures, and they don’t aggregate for free. The designs for post-quantum consensus deal with this in different ways, so they ask very different amounts of data from a node. In this post I compare them by one number: how many bytes a node must receive in a slot. I then look at the worst case under PQ-Orbit, the design scheduled for Izar.</p>
<p>The full calculation is in <a href="https://notes.ethereum.org/@cskiraly/pq-