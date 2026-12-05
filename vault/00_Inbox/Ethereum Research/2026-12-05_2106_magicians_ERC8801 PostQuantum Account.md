---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8801 Post-Quantum Account"
author: ""
pub_date: "Sat, 05 Dec 2026 08:00:08 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/erc-8801-post-quantum-account/30621"
---
# ERC-8801 Post-Quantum Account

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8801-post-quantum-account/30621)  |  Sat, 05 Dec 2026 08:00:08 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-4337 및 EIP-7702 기반의 계정 추상화 환경에서 포스트 퀀텀 서명(ML-DSA, SLH-DSA)을 검증할 수 있는 ERC-8801 표준안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 테마와 직접 연관되어 있으며, 향후 기관 DeFi 도입 시 필수적인 보안 표준으로 자리 잡을 수 있는 핵심 리서치 주제입니다.

## 원문 미리보기
<p>Account abstraction is the one place a signature scheme can be replaced without touching the protocol. EIP-4337 and EIP-7702 let an account define how it authenticates a user operation. This ERC uses that hook to let an account authenticate with a post quantum signature.</p>
<p>The precompiles that verify the signature are EIP-8355 for ML-DSA and EIP-8800 for SLH-DSA. What is missing is the account layer that names a scheme, holds a post quantum credential and verifies a user operation against it. This ERC is that layer.</p>
<p>What the draft specifies</p>
<ul>
<li>A scheme registry that na