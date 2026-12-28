---
source: "Ethereum Research"
source_type: research
title: "Sponsored EIP-7702 stealth sweeps with an optional Groth16 Proof of Innocence"
author: ""
pub_date: "Sun, 27 Dec 2026 18:41:35 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-28
sources:
  - "https://ethresear.ch/t/sponsored-eip-7702-stealth-sweeps-with-an-optional-groth16-proof-of-innocence/26561"
---
# Sponsored EIP-7702 stealth sweeps with an optional Groth16 Proof of Innocence

> 출처: [Ethereum Research](https://ethresear.ch/t/sponsored-eip-7702-stealth-sweeps-with-an-optional-groth16-proof-of-innocence/26561)  |  Sun, 27 Dec 2026 18:41:35 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** EIP-7702와 선택적 Groth16 영지식 증명(Proof of Innocence)을 결합한 스텔스 주소 자산 스윕 레퍼런스 구현체 제안

**리서치 앵글:** 계정 추상화(EIP-7702) 및 프라이버시 기술 결합이 Aave 등 주요 DeFi 프로토콜의 기관 도입 및 자금세탁 방지(AML)에 미치는 영향 분석 필요

## 원문 미리보기
<h3><a name="p-63703-reference-implementation-1" class="anchor" href="https://ethresear.ch#p-63703-reference-implementation-1" aria-label="Heading link"></a>Reference implementation</h3>
<ul>
<li><a href="https://github.com/siriusthemaster/stealth-poi-7702" rel="noopener nofollow ugc"><code>siriusthemaster/stealth-poi-7702</code></a> at <code>main</code> commit <code>66fca31</code></li>
</ul>
<h2><a name="p-63703-problem-2" class="anchor" href="https://ethresear.ch#p-63703-problem-2" aria-label="Heading link"></a>Problem</h2>
<p>A one-time ERC-5564 stealth address that receives an ERC-20 asset