---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "A look-alike 'USDC' on Base today: 1.3 million transfers in six hours, and three checks wallets can make"
author: ""
pub_date: "Sun, 06 Dec 2026 18:08:24 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethereum-magicians.org/t/a-look-alike-usdc-on-base-today-1-3-million-transfers-in-six-hours-and-three-checks-wallets-can-make/30653"
---
# A look-alike "USDC" on Base today: 1.3 million transfers in six hours, and three checks wallets can make

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/a-look-alike-usdc-on-base-today-1-3-million-transfers-in-six-hours-and-three-checks-wallets-can-make/30653)  |  Sun, 06 Dec 2026 18:08:24 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** Base 네트워크에서 유니코드 문자를 악용해 공식 USDC로 위장한 스캠 토큰이 6시간 동안 130만 건 이상 전송되는 사건이 발생했습니다.

**리서치 앵글:** 기관 DeFi 도입 및 사용자 자산 보호 측면에서 L2 네트워크 상의 피싱 및 토큰 위장 공격에 대한 보안 리스크 분석이 필요합니다.

## 원문 미리보기
<p>Measured on Base mainnet today, 6 December 2026.</p>
<p>From 12:24 UTC one token contract, <code>0x34b931710afbbc2bc9a531495e9050552b5b7889</code>, began emitting Transfer events at scale: 1,302,747 of them by 18:05 UTC, to 475,354 distinct receiving addresses (counted with eth_getLogs on a public node). Its name and symbol read as “USDC” but are built from other scripts: U+A4F4 (Lisu letter U), U+054F (Armenian), U+13A0 (Cherokee) and U+216D (Roman numeral one hundred), with U+17B5, a Khmer character that renders as nothing, between them. Decimals: 6.</p>
<p>We watch the paying wallets of 