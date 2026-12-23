---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8554: Fast Beacon Block Broadcast"
author: ""
pub_date: "Wed, 23 Dec 2026 11:52:17 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethereum-magicians.org/t/eip-8554-fast-beacon-block-broadcast/30908"
---
# EIP-8554: Fast Beacon Block Broadcast

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8554-fast-beacon-block-broadcast/30908)  |  Wed, 23 Dec 2026 11:52:17 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8554는 포스트 퀀텀 서명 도입으로 커진 비콘 블록을 gossipsub를 통해 검증 가능한 청크로 빠르게 전송하는 방안을 논의합니다.

**리서치 앵글:** LST/LRT 구조 및 이더리움 합의 레이어의 포스트 퀀텀 보안 업그레이드가 스테이킹 인프라에 미치는 영향 분석과 연관됩니다.

## 원문 미리보기
<p>Discussion topic for <a href="https://github.com/ethereum/EIPs/pull/12890" rel="noopener nofollow ugc">EIP-8554: Fast Beacon Block Broadcast</a>.</p>
<p>EIP-8554 sends the beacon block body over gossipsub as verifiable chunks.</p>
<p>Post-quantum signatures make beacon blocks large again. Without aggregation, as in pq-orbit (<a href="https://eips.ethereum.org/EIPS/eip-8558" rel="noopener nofollow ugc">EIP-8558</a>), a block carries each attester’s XMSS signature, 2,264 bytes in the consensus specifications’ Izar upgrade. That is 0.58 MB for one slot’s 256 signatures, and up to 2.32 MB, four