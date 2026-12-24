---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC: Token-Agnostic Credential Verification"
author: ""
pub_date: "Thu, 24 Dec 2026 06:50:34 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethereum-magicians.org/t/erc-token-agnostic-credential-verification/30937"
---
# ERC: Token-Agnostic Credential Verification

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-token-agnostic-credential-verification/30937)  |  Thu, 24 Dec 2026 06:50:34 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 기존 토큰의 수정 없이 토큰 무관하게 자격 증명을 검증할 수 있는 레이어를 제안하여 유동성 풀이나 대출 시장 등 금융 애플리케이션에 활용할 수 있도록 하는 표준안입니다.

**리서치 앵글:** Aave나 Morpho 같은 대출 시장 및 기관 DeFi 도입 과정에서 규제 준수나 신용 기반 자격 검증을 구현하는 데 활용될 수 있습니다.

## 원문 미리보기
<p>Pull request: <a href="https://github.com/ethereum/ERCs/pull/2419" class="inline-onebox" rel="noopener nofollow ugc">Add ERC: Token-Agnostic Credential Verification by hcchen-bankoftaiwan · Pull Request #2419 · ethereum/ERCs · GitHub</a></p>
<h3><a name="p-79464-what-this-proposes-1" class="anchor" href="https://ethereum-magicians.org#p-79464-what-this-proposes-1" aria-label="Heading link"></a>What this proposes</h3>
<p>A credential verification layer that works alongside any token without modifying it. It is aimed at financial applications such as liquidity pools, lending markets and vault