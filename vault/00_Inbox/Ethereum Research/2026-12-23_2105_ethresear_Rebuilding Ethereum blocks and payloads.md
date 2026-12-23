---
source: "Ethereum Research"
source_type: research
title: "Rebuilding Ethereum blocks and payloads from data the network already holds"
author: ""
pub_date: "Wed, 23 Dec 2026 09:47:11 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethresear.ch/t/rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds/26525"
---
# Rebuilding Ethereum blocks and payloads from data the network already holds

> 출처: [Ethereum Research](https://ethresear.ch/t/rebuilding-ethereum-blocks-and-payloads-from-data-the-network-already-holds/26525)  |  Wed, 23 Dec 2026 09:47:11 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 이더리움 블록 데이터를 직접 전송하는 대신 이미 네트워크에 존재하는 데이터의 목록(레시피)을 전송하여 대역폭을 절감하는 새로운 블록 재구성 방식 제안.

**리서치 앵글:** L2 확장성 및 블록 공간 효율화와 직결되며, 롤업 및 이더리움 메인넷의 데이터 가용성 비용 최적화에 영향을 미칩니다.

## 원문 미리보기
<p><strong>TL;DR.</strong></p>
<ul>
<li>Much of what an Ethereum block or payload carries <strong>has already crossed the network before the block does</strong>: public transactions, blob data, votes, the parent’s execution requests.</li>
<li>Instead of sending those bytes again, a producer could send a <em>recipe</em>: an authenticated list naming the contents and their order. Each node fills what local pools hold, and <strong>peers serve the missing items before anyone has rebuilt the whole block.</strong></li>
<li>Three things decide what a reference buys: holders at release save bytes, a p