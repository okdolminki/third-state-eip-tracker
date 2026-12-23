---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Pre-ERC: Account covenants that survive key and wallet changes"
author: ""
pub_date: "Tue, 22 Dec 2026 18:28:21 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethereum-magicians.org/t/pre-erc-account-covenants-that-survive-key-and-wallet-changes/30899"
---
# Pre-ERC: Account covenants that survive key and wallet changes

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/pre-erc-account-covenants-that-survive-key-and-wallet-changes/30899)  |  Tue, 22 Dec 2026 18:28:21 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 지갑 키나 코드 변경에도 유지되는 금융적 약정(Account covenants)을 통해 대출 및 에이전트 경제에서 지속 가능한 계약 권리를 부여하는 새로운 Pre-ERC 표준이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 측면에서, 스마트 계정의 업그레이드 가능성과 대출·자산 관리 프로토콜의 신뢰성을 보장하는 핵심 인프라로 작용할 수 있습니다.

## 원문 미리보기
<p>Across DeFi and agentic activity, financial commitments can outlast the authority of the people or agents who make them. Suppose a loan is secured by a position held in a smart account. An upgrade can keep the address, the keys and every stored record, yet remove the function the lender needs to collect.</p>
<p>I propose account covenants: rights that an account grants voluntarily to a third party and can’t cancel alone. The holder keeps using the assets within the agreed limits. The right stays enforceable when the owner, the keys or the wallet code change.</p>
<h2><a name="p-79341-how-it-