---
source: "Ethereum Research"
source_type: research
title: "Post-quantum stealth payments after Glamsterdam: measured ERC-8441 costs and a one-slot registry commitment"
author: ""
pub_date: "Fri, 04 Dec 2026 15:17:55 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337"
---
# Post-quantum stealth payments after Glamsterdam: measured ERC-8441 costs and a one-slot registry commitment

> 출처: [Ethereum Research](https://ethresear.ch/t/post-quantum-stealth-payments-after-glamsterdam-measured-erc-8441-costs-and-a-one-slot-registry-commitment/26337)  |  Fri, 04 Dec 2026 15:17:55 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** Glamsterdam 업그레이드 이후 포스트 퀀텀 스텔스 결제를 위한 ERC-8441 비용 측정 및 원슬롯 레지스트리 커밋먼트 분석.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 L2 확장성 테마와 연계하여 기관 DeFi 도입 시 프라이버시 강화 결제 인프라에 미치는 영향 분석 필요.

## 원문 미리보기
<p>Post-quantum stealth payments after Glamsterdam: measured ERC-8441 costs and a one-slot registry commitment</p>
<p><strong>TL;DR</strong></p>
<ul>
<li>I measured the full <a href="https://eips.ethereum.org/EIPS/eip-8441" rel="noopener nofollow ugc">ERC-8441</a> flow (ERC-5564 <code>schemeId</code> 3: register, announce, pay, scan, sweep) on Sepolia, on Ethereum mainnet under pre-Glamsterdam pricing, and on an anvil fork of mainnet, against the same canonical announcer and registry.</li>
<li>Mainnet does not run <a href="https://eips.ethereum.org/EIPS/eip-8037" rel="noopener nofollow ugc">EI