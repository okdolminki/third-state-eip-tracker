---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Bitmap-Based Chunk Broadcast"
author: ""
pub_date: "Wed, 23 Dec 2026 12:26:53 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethereum-magicians.org/t/bitmap-based-chunk-broadcast/30909"
---
# Bitmap-Based Chunk Broadcast

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/bitmap-based-chunk-broadcast/30909)  |  Wed, 23 Dec 2026 12:26:53 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 비콘 블록의 청크를 Waggle을 통해 전송하는 'Bitmap-Based Chunk Broadcast' EIP에 대한 논의 내용입니다.

**리서치 앵글:** L2 확장성 및 이더리움 코어 네트워크 성능 개선 관점에서 중기적으로 Arbitrum 등 L2의 데이터 가용성과 전파 속도에 영향을 줄 수 있습니다.

## 원문 미리보기
<p>Discussion topic for Bitmap-Based Chunk Broadcast, an EIP that sends the beacon block’s chunks over Waggle. The pull request is <a href="https://github.com/ethereum/EIPs/pull/13020" rel="noopener nofollow ugc">#13020</a>.</p>
<p>It builds on <a href="https://ethereum-magicians.org/t/eip-8554-fast-beacon-block-broadcast/30908">EIP-8554: Fast Beacon Block Broadcast</a>, which splits the block into chunks that a node can verify one by one, and sends them over gossipsub. This EIP keeps EIP-8554’s header, chunks and checks, and replaces only the way in which nodes exchange them.</p>
<p>Nodes tel