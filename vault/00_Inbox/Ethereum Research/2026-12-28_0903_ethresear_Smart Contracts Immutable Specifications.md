---
source: "Ethereum Research"
source_type: research
title: "Smart Contracts: Immutable Specifications, Mutable Implementations"
author: ""
pub_date: "Sun, 27 Dec 2026 22:35:09 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-28
sources:
  - "https://ethresear.ch/t/smart-contracts-immutable-specifications-mutable-implementations/26566"
---
# Smart Contracts: Immutable Specifications, Mutable Implementations

> 출처: [Ethereum Research](https://ethresear.ch/t/smart-contracts-immutable-specifications-mutable-implementations/26566)  |  Sun, 27 Dec 2026 22:35:09 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** 스마트 컨트랙트의 구현을 변경하면서도 타 컨트랙트가 의존하는 불변의 보장 규칙을 유지하는 방법에 대한 연구 제안입니다.

**리서치 앵글:** Aave 등 커버리지 프로토콜이 의존하는 토큰 잔고 규칙 등 불변성을 유지하면서 구현체를 안전하게 업그레이드하는 아키텍처는 기관 DeFi 및 계정 추상화(EIP-7702) 도입 관점에서 매우 중요합니다.

## 원문 미리보기
<p>Could smart contracts change their implementations while keeping the guarantees other contracts depend on?</p>
<p>Consider a token with a cheaper way to implement transfers. A lending market (e.g., Aave) using it still needs to know its balance rules hold (e.g., <span class="math">\sum_a \mathrm{balance}(a) = \mathrm{totalSupply}</span>).</p>
<p></p><div class="lightbox-wrapper"><a class="lightbox" href="https://ethresear.ch/uploads/default/original/3X/b/0/b0055f68f2c53bf33bd2bcb284ca3788cb2d3a24.png" data-download-href="https://ethresear.ch/uploads/default/b0055f68f2c53bf33bd2bcb284ca3788c