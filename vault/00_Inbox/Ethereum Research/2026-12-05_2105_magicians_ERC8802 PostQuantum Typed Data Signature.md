---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8802 Post-Quantum Typed Data Signatures"
author: ""
pub_date: "Sat, 05 Dec 2026 08:05:23 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/erc-8802-post-quantum-typed-data-signatures/30622"
---
# ERC-8802 Post-Quantum Typed Data Signatures

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8802-post-quantum-typed-data-signatures/30622)  |  Sat, 05 Dec 2026 08:05:23 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 양자 저항 계정(ERC-8801)이 생태계 내 오프체인 서명 및 인증을 수행할 수 있도록 타입 데이터 서명을 정의하는 ERC-8802 제안이 발의되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 양자 저항성 도입에 따른 커버리지 프로토콜들의 지갑 인증 구조 변화에 즉각적인 영향을 미칩니다.

## 원문 미리보기
<p>Off chain typed data signing under EIP-712 is how a wallet proves a user’s intent to a contract without a transaction. Permits, orders, delegations, votes and session grants all rest on it, and all recover the signer through elliptic curve recovery. A post quantum account, ERC-8801, has no way to sign a permit or an order the rest of the ecosystem accepts, because that recovery does not apply to a post quantum scheme.</p>
<p>ERC-1271 already lets a contract account answer whether a signature over a hash is valid. This ERC defines how a post quantum account answers that question, so a dapp v