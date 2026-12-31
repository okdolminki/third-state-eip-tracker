---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8595: SHAKE Beacon Block Root in the EVM"
author: ""
pub_date: "Wed, 30 Dec 2026 12:45:07 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-31
sources:
  - "https://ethereum-magicians.org/t/eip-8595-shake-beacon-block-root-in-the-evm/31036"
---
# EIP-8595: SHAKE Beacon Block Root in the EVM

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8595-shake-beacon-block-root-in-the-evm/31036)  |  Wed, 30 Dec 2026 12:45:07 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8595는 비콘 체인 루트의 해시 알고리즘 변경(SHAKE256)에 따른 기존 EIP-4788 스마트컨트랙트 검증 중단 문제를 다루고 있습니다.

**리서치 앵글:** LST/LRT 구조 및 L2 확장성 테마와 직접 연관되며, 비콘 체인 데이터 검증에 의존하는 프로토콜들의 인프라 안정성에 즉각적인 영향을 미칩니다.

## 원문 미리보기
<p>EIP-4788 lets contracts verify beacon chain data through SHA-256 roots. EIP-8526 defines SHAKE256/320 roots with 40 bytes. Frame transactions already build on it, and <a class="mention" href="https://ethereum-magicians.org/u/etan-status">@etan-status</a> <a href="https://ethereum-magicians.org/t/ssz-shake256-320-merkleization/30554/10">plans</a> a follow-up EIP that moves the beacon chain to it, probably after Izar. If that happens, every contract that verifies such proofs breaks at once, no matter which field it reads. The EIP-4788 contract can’t hold the new roots either, because it store