---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Relayed token signatures after migration to post-quantum accounts: results from hegota-devnet-0"
author: ""
pub_date: "Tue, 15 Dec 2026 02:16:38 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-15
sources:
  - "https://ethereum-magicians.org/t/relayed-token-signatures-after-migration-to-post-quantum-accounts-results-from-hegota-devnet-0/30787"
---
# Relayed token signatures after migration to post-quantum accounts: results from hegota-devnet-0

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/relayed-token-signatures-after-migration-to-post-quantum-accounts-results-from-hegota-devnet-0/30787)  |  Tue, 15 Dec 2026 02:16:38 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 포스트 퀀텀 계정 마이그레이션(EIP-7851 및 EIP-8151) 환경에서 가스리스 전송 및 스폰서드 퍼밋 등의 릴레이 토큰 서명 흐름을 테스트한 hegota-devnet-0 실증 결과 공유.

**리서치 앵글:** 계정 추상화(EIP-7702 포함) 및 포스트 퀀텀 전환이 커버리지 프로토콜들의 가스리스 트랜잭션 및 릴레이어 인프라에 미치는 영향 분석과 직결됩니다.

## 원문 미리보기
<p>I run payment relayers (gasless transfers, sponsored permits, x402 settlement), so I wanted to see which relayed flows still settle once a payer migrates: an ECDSA-disabled delegation under EIP-7851 (<code>0xef0101</code>) plus the restricted <code>ecrecover</code> from EIP-8151.</p>
<p>hegota-devnet-0 already runs both, so I tested the flows there instead of reasoning from the specs. Each case is an <code>eth_call</code> with state overrides. Nothing is deployed and no faucet is needed, but the devnet client executes the calls with its own EIP-8151 <code>ecrecover</code>.</p>
<p>Repo, repr