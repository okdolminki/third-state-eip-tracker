---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "HashChain - A Smart Wallet Hash Based Key Chain"
author: ""
pub_date: "Sun, 06 Dec 2026 00:49:39 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-06
sources:
  - "https://ethereum-magicians.org/t/hashchain-a-smart-wallet-hash-based-key-chain/30640"
---
# HashChain - A Smart Wallet Hash Based Key Chain

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/hashchain-a-smart-wallet-hash-based-key-chain/30640)  |  Sun, 06 Dec 2026 00:49:39 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** HashChain은 단일 장기 키 대신 일회성 ECDSA 키 체인을 사용하여 스마트 컨트랙트 지갑을 승인하는 실험적 구현체입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트 지갑 보안 아키텍처 테마와 연관됨.

## 원문 미리보기
<p>Repo: <a href="http://github.com/pr0toshi/hashwallet" class="inline-onebox" rel="noopener nofollow ugc">GitHub - pr0toshi/hashwallet: HashChainWallet: a smart contract wallet opened by a chain of one-time ECDSA keys, with its SDK · GitHub</a></p>
<p>Unaudited - experimental implementation and SDK</p>
<p>tldr</p>
<p>HashChain is a smart contract wallet authorized by a backward-spent hashchain of one-time ECDSA keys instead of a single long-lived key.</p>
<p>Each call is authorized by a private key that is valid once and permanently invalidated on execution. The contract stores only a single 