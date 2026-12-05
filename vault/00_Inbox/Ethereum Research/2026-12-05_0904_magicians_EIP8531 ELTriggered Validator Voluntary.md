---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8531: EL-Triggered Validator Voluntary Exits"
author: ""
pub_date: "Fri, 04 Dec 2026 13:04:20 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/eip-8531-el-triggered-validator-voluntary-exits/30603"
---
# EIP-8531: EL-Triggered Validator Voluntary Exits

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8531-el-triggered-validator-voluntary-exits/30603)  |  Fri, 04 Dec 2026 13:04:20 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8531은 기존 Consensus Layer 중심의 자발적 검증자 이탈 절차를 Execution Layer 시스템 계약으로 대체하여 가스비 지불과 함께 출금 요청을 처리하는 제안입니다.

**리서치 앵글:** Lido, Ether.fi 등 커버리지 내 LST/LRT 프로토콜의 검증자 인프라 및 출금 자동화 효율성에 직접적인 영향을 미칩니다.

## 원문 미리보기
<p>Discussion topic for <a href="https://github.com/ethereum/EIPs/pull/12807" rel="noopener nofollow ugc">EIP-8531: EL-Triggered Validator Voluntary Exits</a>. The number is provisional.</p>
<p>The proposal replaces the separate CL signed voluntary-exit operation and gossip topic with an EL system contract. Anyone can submit an XMSS exit authorization, paying transaction gas and a request fee. The contract verifies it and queues the public key; the CL retains authority, eligibility and exit-churn checks.</p>
<p>The request follows the current PQ consensus proposal’s key-only shape. It has no s