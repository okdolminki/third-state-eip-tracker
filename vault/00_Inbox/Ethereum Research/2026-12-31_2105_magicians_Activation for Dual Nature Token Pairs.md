---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Activation for Dual Nature Token Pairs"
author: ""
pub_date: "Thu, 31 Dec 2026 00:37:39 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-31
sources:
  - "https://ethereum-magicians.org/t/activation-for-dual-nature-token-pairs/31059"
---
# Activation for Dual Nature Token Pairs

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/activation-for-dual-nature-token-pairs/31059)  |  Thu, 31 Dec 2026 00:37:39 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** ERC-7631을 확장하여 소유자가 이중 성격 토큰 쌍의 요소를 소각할 수 있도록 하는 제안입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 LST/LRT 구조와 연계하여 토큰 표준 변화가 DeFi 유동성과 자산 관리 메커니즘에 미치는 영향 분석이 필요합니다.

## 원문 미리보기
<p><strong>Requires</strong> <a href="https://eips.ethereum.org/EIPS/eip-20" rel="noopener nofollow ugc">ERC-20</a>, <a href="https://eips.ethereum.org/EIPS/eip-165" rel="noopener nofollow ugc">ERC-165</a>, <a href="https://eips.ethereum.org/EIPS/eip-721" rel="noopener nofollow ugc">ERC-721</a>, <a href="https://eips.ethereum.org/EIPS/eip-7631" rel="noopener nofollow ugc">ERC-7631</a></p>
<h2><a name="p-79968-abstract-1" class="anchor" href="https://ethereum-magicians.org#p-79968-abstract-1" aria-label="Heading link"></a>Abstract</h2>
<p>This proposal extends ERC-7631 so an owner can burn the 