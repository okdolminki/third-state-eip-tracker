---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Rolling-xmss: a post-quantum smart account with 572-byte hash-based signatures"
author: ""
pub_date: "Sat, 26 Dec 2026 04:29:52 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-26
sources:
  - "https://ethereum-magicians.org/t/rolling-xmss-a-post-quantum-smart-account-with-572-byte-hash-based-signatures/30969"
---
# Rolling-xmss: a post-quantum smart account with 572-byte hash-based signatures

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/rolling-xmss-a-post-quantum-smart-account-with-572-byte-hash-based-signatures/30969)  |  Sat, 26 Dec 2026 04:29:52 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 신규 프리컴파일 없이 keccak256만을 활용해 572바이트의 해시 기반 서명을 제공하는 포스트 퀀텀 스마트 계정 'Rolling-xmss' 제안

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트 컨트랙트 지갑 보안 측면에서 포스트 퀀텀 암호학 도입 가능성을 평가하는 데 기여함

## 원문 미리보기
<p>I want to share a smart account I have been working on and get feedback on it.</p>
<p>Its signatures are hash-based and need only keccak256, no new precompile. The idea: every transaction is signed by its own tiny XMSS tree of 4 one-time keys, and the same transaction commits to the root of the next tree. So the account stores one root, and the signature carries almost no Merkle path.</p>
<p>What that gives, for a whole transaction:</p>
<ul>
<li>572-byte signature. Falcon-512 takes 666, ML-DSA-44 2,420.</li>
<li>69,797 gas for a direct call.</li>
<li>135,899 gas through ERC-4337, where a mi