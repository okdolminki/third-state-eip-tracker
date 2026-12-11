---
source: "Ethereum Research"
source_type: research
title: "G3B: The Geth GigaGas Builder"
author: ""
pub_date: "Thu, 10 Dec 2026 17:51:31 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-11
sources:
  - "https://ethresear.ch/t/g3b-the-geth-gigagas-builder/26395"
---
# G3B: The Geth GigaGas Builder

> 출처: [Ethereum Research](https://ethresear.ch/t/g3b-the-geth-gigagas-builder/26395)  |  Thu, 10 Dec 2026 17:51:31 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** 현재 하드웨어에서 12초 슬롯 기준 단일 스레드로 1기가가스(Gigagas) 블록 생성이 가능함을 분석한 연구입니다.

**리서치 앵글:** L2 확장성과 MEV 구조에 직접적인 영향을 미치는 이더리움 실행 레이어 성능 최적화 테마와 밀접합니다.

## 원문 미리보기
<p><em>Joint work with Faheel Mohammad (<a class="mention" href="https://ethresear.ch/u/faheelsattar">@faheelsattar</a>).</em></p>
<p><strong>TL;DR.</strong> A node can build gigagas blocks (a billion gas a block) on today’s hardware, but how depends on the time it has. <strong>At 12-second slots, the work moves earlier:</strong> most of a block’s transactions wait in the pool for seconds, and most of what executing them computes still holds when the block is built, so the block itself can be put together on a single thread. <strong>At a hypothetical one-second slot</strong>, the work has to <