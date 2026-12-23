---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "New EIP: System Contract For Default Frame Transaction Account Delegation"
author: ""
pub_date: "Tue, 22 Dec 2026 12:46:47 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethereum-magicians.org/t/new-eip-system-contract-for-default-frame-transaction-account-delegation/30893"
---
# New EIP: System Contract For Default Frame Transaction Account Delegation

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/new-eip-system-contract-for-default-frame-transaction-account-delegation/30893)  |  Tue, 22 Dec 2026 12:46:47 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8141 프레임 트랜잭션에서 분리된 '시스템 계약 기본 계정'을 정의하여, 사용자에게 추가적인 계정 추상화 위험 없이 PQAI 안전성을 제공하고 스마트 컨트랙트 지갑 호환성을 높이는 새로운 EIP 제안입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 L2 확장성 테마와 직접 연관되며, 향후 사용자 온보딩 및 기관 DeFi 도입의 UX 개선에 핵심적인 영향을 미칩니다.

## 원문 미리보기
<p>Discussion topic for EIP-XXXX: System Contract For Default Frame Transaction Account Delegation</p>
<p>TLDR:</p>
<p>Definition of the <strong>System Contract Default Account"</strong> for Frame Trasnactions that acts as a small and simple Smart Contract Account to all other contracts and tooling. Extracts the rapidly evolving “default account” section from the more mature EIP-8141 Frame Transactions EIP.<br>
Provides users with PQAI safety without the extra risk associated with rolling your own account abstraction configuration.<br>
Compatible with some important ERCs and allows future smar