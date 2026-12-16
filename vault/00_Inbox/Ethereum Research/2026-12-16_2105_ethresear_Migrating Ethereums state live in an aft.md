---
source: "Ethereum Research"
source_type: research
title: "Migrating Ethereum's state live, in an afternoon, on half the recommended hardware"
author: ""
pub_date: "Wed, 16 Dec 2026 10:53:34 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-16
sources:
  - "https://ethresear.ch/t/migrating-ethereums-state-live-in-an-afternoon-on-half-the-recommended-hardware/26447"
---
# Migrating Ethereum's state live, in an afternoon, on half the recommended hardware

> 출처: [Ethereum Research](https://ethresear.ch/t/migrating-ethereums-state-live-in-an-afternoon-on-half-the-recommended-hardware/26447)  |  Wed, 16 Dec 2026 10:53:34 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 이더리움의 상태 머클-패트리샤 트리를 파티셔닝된 이진 트리(PBT)로 마이그레이션하기 위한 EIP-8297 기반의 효율적인 라이브 상태 전환 방안이 제안되었습니다.

**리서치 앵글:** L2 확장성 및 이더리움 코어 업그레이드가 향후 인프라와 커버리지 프로토콜들의 상태 증명 구조에 미칠 장기적 영향을 분석할 수 있습니다.

## 원문 미리보기
<p><em>Co-authored with <a class="mention" href="https://ethresear.ch/u/cperezz">@CPerezz</a></em></p>
<p>Work is underway to replace Ethereum’s Merkle-Patricia trie (MPT) with the Partitioned Binary Tree (PBT). The new structure described in <a href="https://eips.ethereum.org/EIPS/eip-8297" rel="noopener nofollow ugc">EIP-8297</a> aims to reduce state proof sizes and make future upgrades easier. However, this change requires a state migration. All the existing accounts, storage and code must be moved to the new tree.</p>
<p>For this, we propose the offline migration specified in <a href="http