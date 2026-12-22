---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Stork Wallet: a post-quantum WOTS vault live on Polygon — scrutiny requested"
author: ""
pub_date: "Tue, 22 Dec 2026 03:10:04 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-22
sources:
  - "https://ethereum-magicians.org/t/stork-wallet-a-post-quantum-wots-vault-live-on-polygon-scrutiny-requested/30887"
---
# Stork Wallet: a post-quantum WOTS vault live on Polygon — scrutiny requested

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/stork-wallet-a-post-quantum-wots-vault-live-on-polygon-scrutiny-requested/30887)  |  Tue, 22 Dec 2026 03:10:04 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 폴리곤 메인넷에 포스트 퀀텀 WOTS 키 회전과 Default-Deny 허가제를 적용한 Stork Wallet 볼트가 배포되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 관점에서 양자 저항성 지갑과 스마트컨트랙트 볼트 보안 구조에 시사점을 제공합니다.

## 원문 미리보기
<p>Office of Arshad Khalil Redd — DBPrecept Clearing House. Proof first, claim second.</p>
<p>What I’m doing: Stork Wallet is a PQ vault for idle funds — a bank-visit vault, not a daily wallet. Immutable, no seed words, per-spend WOTS key rotation, Default-Deny permits: bounded, expiring, revocable, cap drawn down until exhausted. It is the custody half of the DBPrecept Standard.</p>
<p>Operational dates: factory deployed Polygon mainnet December 10, 2026. Three vault pairs created by December 11, 2026. First verified USDC spend with rotation wotsIndex 0 to 1, block 98871048, December 11, 2026