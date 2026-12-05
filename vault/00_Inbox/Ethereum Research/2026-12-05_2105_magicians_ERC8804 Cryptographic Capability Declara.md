---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8804 Cryptographic Capability Declaration"
author: ""
pub_date: "Sat, 05 Dec 2026 08:22:41 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/erc-8804-cryptographic-capability-declaration/30624"
---
# ERC-8804 Cryptographic Capability Declaration

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8804-cryptographic-capability-declaration/30624)  |  Sat, 05 Dec 2026 08:22:41 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 스마트 계약이 양자 보안 서명 및 암호화 상태를 온체인에서 선언할 수 있는 표준인 ERC-8804가 제안되었습니다.

**리서치 앵글:** 기관 DeFi 도입 및 LST/LRT 등 커버리지 프로토콜의 장기적 양자 보안 마이그레이션 관점에서 모니터링이 필요합니다.

## 원문 미리보기
<p>A post quantum migration happens contract by contract, and nothing today lets a reader learn where a given contract stands. A wallet about to send value cannot tell whether an account still authenticates with an elliptic curve signature. A tool reporting a protocol’s readiness cannot count which of its contracts have moved. A counterparty that only wants to interact with a quantum secure account has no way to check.</p>
<p>The schemes are already named by a single byte in ERC-8801 for signatures and ERC-8803 for encryption. What is missing is a standard way for a contract to declare which b