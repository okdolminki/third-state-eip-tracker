---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Draft ERC: Custodied Physical Asset Redemption (ERC721Custodied)"
author: ""
pub_date: "Fri, 04 Dec 2026 21:44:22 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/draft-erc-custodied-physical-asset-redemption-erc721custodied/30611"
---
# Draft ERC: Custodied Physical Asset Redemption (ERC721Custodied)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/draft-erc-custodied-physical-asset-redemption-erc721custodied/30611)  |  Fri, 04 Dec 2026 21:44:22 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 제3자 보관 물리적 자산(와인, 명품, 미술품 등)을 온체인에서 ERC-721 타이틀 토큰으로 거래하고 최종 상환할 수 있는 모듈형 확장 표준(ERC721Custodied)이 제안되었습니다.

**리서치 앵글:** RWA(실물자산) 토큰화 및 기관 DeFi 도입 테마와 밀접하게 연관되어 향후 실물 연계 자산의 구조적 진화를 분석하는 데 활용될 수 있습니다.

## 원문 미리보기
<h3><a name="p-77882-summary-1" class="anchor" href="https://ethereum-magicians.org#p-77882-summary-1" aria-label="Heading link"></a>Summary</h3>
<p>This proposal defines a modular extension to ERC-721 for unique physical assets held under third-party custody (vaulted wine, graded collectibles, luxury watches, certified gemstones, artworks) that trade on-chain as title tokens until a final holder redeems the physical item.</p>
<ul>
<li>Full EIP-1 Draft: <a href="https://github.com/deucalionn/erc721-custodied/blob/main/ERC-DRAFT.md" class="inline-onebox" rel="noopener nofollow ugc">erc721-custo