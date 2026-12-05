---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8810: Post-Quantum Recovery Registry"
author: ""
pub_date: "Sat, 05 Dec 2026 10:34:07 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/erc-8810-post-quantum-recovery-registry/30626"
---
# ERC-8810: Post-Quantum Recovery Registry

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8810-post-quantum-recovery-registry/30626)  |  Sat, 05 Dec 2026 10:34:07 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** secp256k1 서명이 안전할 때 포스트 퀀텀 키를 미리 커밋하여 양자 공격에 대비하는 무허가·수수료 없는 ERC-8810 복구 레지스트리가 메인넷에 배포되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 관점에서 Aave, Lido 등 커버리지 프로토콜의 장기 보안 아키텍처에 직접적인 영향을 미치는 리서치 테마입니다.

## 원문 미리보기
<p>Accounts commit to a post-quantum key now, while secp256k1 is still safe. The first entry is final against ECDSA: a later break of the key can’t replace, append to or revoke it. Corrections use a hash secret (sealed, then revealed seven days later), never the key.</p>
<p>It’s live on mainnet: <a href="https://etherscan.io/address/0x0000000000002128fD14004c9f5EA831e93f2022#code" rel="noopener nofollow ugc"><code>0x0000000000002128fD14004c9f5EA831e93f2022</code></a>, verified, no owner, no upgrade path, no fees.</p>
<p><strong>Where it fits</strong></p>
<p>The plan for PQ accounts is clear: E