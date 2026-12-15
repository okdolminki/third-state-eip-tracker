---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC: Relayable Vouches for Restricted ecRecover"
author: ""
pub_date: "Tue, 15 Dec 2026 02:26:45 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-15
sources:
  - "https://ethereum-magicians.org/t/erc-relayable-vouches-for-restricted-ecrecover/30788"
---
# ERC: Relayable Vouches for Restricted ecRecover

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-relayable-vouches-for-restricted-ecrecover/30788)  |  Tue, 15 Dec 2026 02:26:45 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8151 마이그레이션된 계정의 제한된 ecRecover 문제 해결을 위한 릴레이 바우처 메커니즘을 제안하는 게시글입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 포스트 퀀텀 계정 마이그레이션 환경에서 가스리스(permit, ERC-3009) 트랜잭션 호환성에 직접적인 영향을 미칩니다.

## 원문 미리보기
<p>Under EIP-8151, a migrated account can make <code>ecRecover</code> return its address again by vouching for an exact <code>(hash, v, r, s)</code> in its own transient storage. Only the account’s code can write that slot, so this works when the account sends the transaction. It does not work for relayed flows (gasless <code>permit</code>, ERC-3009 transfers), where the relayer sends the transaction and the payer’s code never runs. In <a href="https://ethereum-magicians.org/t/relayed-token-signatures-after-migration-to-post-quantum-accounts-results-from-hegota-devnet-0/30787">an earlier post<