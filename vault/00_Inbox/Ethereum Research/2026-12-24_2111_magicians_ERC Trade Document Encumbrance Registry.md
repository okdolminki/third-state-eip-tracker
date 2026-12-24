---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC: Trade Document Encumbrance Registry"
author: ""
pub_date: "Thu, 24 Dec 2026 09:34:38 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethereum-magicians.org/t/erc-trade-document-encumbrance-registry/30941"
---
# ERC: Trade Document Encumbrance Registry

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-trade-document-encumbrance-registry/30941)  |  Thu, 24 Dec 2026 09:34:38 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 무역 서류의 중복 담보 제공 문제를 해결하기 위해 표준화된 명명 규칙과 온체인 등기소를 정의하는 ERC 초안입니다.

**리서치 앵글:** Maple, Ondo 등 RWA 및 기관 DeFi 도입 테마와 직접적으로 연관되어 실물 자산 토큰화의 신뢰성을 높이는 핵심 인프라로 작용할 수 있습니다.

## 원문 미리보기
<p>A lender that buys an invoice has no way to know whether another lender bought the same invoice this morning. Banks in some countries have a shared registry for this. Funds and on-chain pools mostly do not, and a deal that crosses a border falls between registries.</p>
<p>This draft defines two things:</p>
<ol>
<li><strong>How to name a trade document.</strong> Two lenders hold different scans of one invoice, so a file hash does not work. The draft takes what is printed on every copy (the number, the year and an identifier of the company that assigned the number), cleans it by fixed rules a