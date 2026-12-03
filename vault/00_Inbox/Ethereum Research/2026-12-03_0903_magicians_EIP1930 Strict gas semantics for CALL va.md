---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-1930: Strict gas semantics for CALL variant"
author: ""
pub_date: "Wed, 02 Dec 2026 13:36:14 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-03
sources:
  - "https://ethereum-magicians.org/t/eip-1930-strict-gas-semantics-for-call-variant/30585"
---
# EIP-1930: Strict gas semantics for CALL variant

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-1930-strict-gas-semantics-for-call-variant/30585)  |  Wed, 02 Dec 2026 13:36:14 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-1930이 Stagnant 상태에서 Draft로 부활하며 엄격한 가스 의미론을 가진 STRICTCALL 및 STRICTDELEGATECALL 도입을 추진하고 있습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트컨트랙트 지갑의 트랜잭션 실행 안전성과 가스 처리에 중기적인 영향을 줄 수 있습니다.

## 원문 미리보기
<p>Hi all,</p>
<p>I am resurrecting <a href="https://eips.ethereum.org/EIPS/eip-1930" rel="noopener nofollow ugc">EIP-1930</a> from Stagnant to Draft, with an updated specification: <a href="https://github.com/ethereum/EIPs/pull/12791" rel="noopener nofollow ugc">ethereum/EIPs#12791</a>. The original discussion was in <a href="https://github.com/ethereum/EIPs/issues/1930" rel="noopener nofollow ugc">ethereum/EIPs#1930</a>; as requested by the editors back then, this thread replaces it.</p>
<p><strong>What it does</strong></p>
<p>It adds <code>STRICTCALL</code>, <code>STRICTDELEGATECALL</code> 