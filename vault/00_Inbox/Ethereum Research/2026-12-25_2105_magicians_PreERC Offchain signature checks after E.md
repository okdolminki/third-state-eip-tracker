---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Pre-ERC: Off-chain signature checks after ECDSA deactivation"
author: ""
pub_date: "Fri, 25 Dec 2026 08:13:04 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-25
sources:
  - "https://ethereum-magicians.org/t/pre-erc-off-chain-signature-checks-after-ecdsa-deactivation/30953"
---
# Pre-ERC: Off-chain signature checks after ECDSA deactivation

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/pre-erc-off-chain-signature-checks-after-ecdsa-deactivation/30953)  |  Fri, 25 Dec 2026 08:13:04 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-7851에 따른 ECDSA 키 비활성화 이후 오프체인 서명 검증 및 permit 등에서 발생할 수 있는 보안 취약점과 이에 대한 표준화 필요성을 다루고 있습니다.

**리서치 앵글:** 계정 추상화(EIP-7702 및 관련 EIP) 확장 관점에서 커버리지 프로토콜들의 오프체인 서명 검증 로직에 미치는 영향 분석이 필요합니다.

## 원문 미리보기
<p>When an account switches off its ECDSA key, the protocol stops the old key, but off-chain verifiers can still accept it. I’d like to see if this is worth a short ERC.</p>
<p>Once an account turns off its ECDSA key under EIP-7851, its code becomes 0xef0101 || delegate. On-chain that blocks ECDSA transactions, and EIP-8151 makes the ecrecover precompile return nothing for it. But that only protects code that goes through the precompile. Both EIPs say so themselves: EIP-7851 notes that contracts checking signatures on their own, such as permit, won’t reject a disabled key automatically, and EI