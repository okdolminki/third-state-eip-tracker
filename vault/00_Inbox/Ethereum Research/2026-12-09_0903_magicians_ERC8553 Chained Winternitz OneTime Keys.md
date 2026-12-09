---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8553: Chained Winternitz One-Time Keys"
author: ""
pub_date: "Tue, 08 Dec 2026 18:30:15 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-09
sources:
  - "https://ethereum-magicians.org/t/erc-8553-chained-winternitz-one-time-keys/30693"
---
# ERC-8553: Chained Winternitz One-Time Keys

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8553-chained-winternitz-one-time-keys/30693)  |  Tue, 08 Dec 2026 18:30:15 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 양자 저항성을 확보하기 위해 해시 기반 일회용 서명 포맷과 체인 규칙을 정의한 ERC-8553 초안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 관점에서 포스트 퀀텀 보안을 위한 계정 권한 부여 메커니즘으로 주목할 필요가 있습니다.

## 원문 미리보기
<p>Discussion thread for a draft ERC: <strong>ERC-8553: Chained Winternitz One-Time Keys</strong>. It’s a hash-based one-time signature format, a key chain rule, and verifier interfaces for post-quantum authorization of what an account does on chain. PR: <a href="https://github.com/ethereum/ERCs/pull/2347" class="inline-onebox" rel="noopener nofollow ugc">Add ERC: Chained Winternitz One-Time Keys by alextitonis · Pull Request #2347 · ethereum/ERCs · GitHub</a></p>
<p><strong>Problem.</strong> The ML-DSA and Falcon precompile proposals are drafts and not scheduled for any fork. Until they ship,