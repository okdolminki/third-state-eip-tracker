---
source: "Ethereum Research"
source_type: research
title: "Protocol One: Interop without added trust assumptions"
author: ""
pub_date: "Sun, 06 Dec 2026 12:48:03 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethresear.ch/t/protocol-one-interop-without-added-trust-assumptions/26352"
---
# Protocol One: Interop without added trust assumptions

> 출처: [Ethereum Research](https://ethresear.ch/t/protocol-one-interop-without-added-trust-assumptions/26352)  |  Sun, 06 Dec 2026 12:48:03 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 추가적인 신뢰 가정 없이 두 롤업 간 비동기 자산 상호운용성을 제공하는 Protocol One의 L1·L2 정산 설계안.

**리서치 앵글:** Arbitrum 및 L2 확장성 테마와 연관되어 향후 멀티체인 자산 이동의 효율성을 높일 수 있는 아키텍처적 시사점을 제공합니다.

## 원문 미리보기
<h2><a name="p-63239-tldr-1" class="anchor" href="https://ethresear.ch#p-63239-tldr-1" aria-label="Heading link"></a>tl;dr</h2>
<p>Protocol One is a design for asynchronous asset interop between two rollups on one L1. A user gives input assets on a source chain, and another gives output assets on a destination chain. The two parties enforce settlement directly. In one L2 transaction, a party both escrows funds on the source chain and commits to a subset of escrows on the destination chain that it deems final and acceptable for settlement. A followup L1 transaction then messages both chains to 