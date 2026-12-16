---
source: "Ethereum Research"
source_type: research
title: "Who authorized the key that signed this transaction?"
author: ""
pub_date: "Tue, 15 Dec 2026 15:03:55 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-16
sources:
  - "https://ethresear.ch/t/who-authorized-the-key-that-signed-this-transaction/26439"
---
# Who authorized the key that signed this transaction?

> 출처: [Ethereum Research](https://ethresear.ch/t/who-authorized-the-key-that-signed-this-transaction/26439)  |  Tue, 15 Dec 2026 15:03:55 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 트레저리 보안에서 양자 암호 서명 도입 시 과거 취약한 ECDSA 키로 등록된 권한의 유효성 문제를 다룬 연구입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 관점에서 지갑 키 관리와 권한 이관 보안에 직접적인 시사점을 제공합니다.

## 원문 미리보기
<p>A treasury requires post-quantum signatures. A member signs a payment with a valid hash-based key. Should the treasury count that vote if an ECDSA key enrolled the signer after the treasury stopped trusting ECDSA?</p>
<p>Consider a wallet with two managers. A uses a scheme the treasury trusts for grants. B uses one it no longer accepts. Either manager can enroll the same laptop with identical permissions.</p>
<p>In a <a href="https://github.com/winterlock-eth/winterlock/blob/ec8b1440c006de4f15767caafa27b1522c65bc68/formal/flat-owner/Flat/External/Examples.lean" rel="noopener nofollow ugc">s