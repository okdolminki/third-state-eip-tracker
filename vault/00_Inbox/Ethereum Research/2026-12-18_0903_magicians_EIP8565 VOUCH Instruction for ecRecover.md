---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8565: VOUCH Instruction for ecRecover"
author: ""
pub_date: "Thu, 17 Dec 2026 17:16:50 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-18
sources:
  - "https://ethereum-magicians.org/t/eip-8565-vouch-instruction-for-ecrecover/30828"
---
# EIP-8565: VOUCH Instruction for ecRecover

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8565-vouch-instruction-for-ecrecover/30828)  |  Thu, 17 Dec 2026 17:16:50 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8565는 ecRecover 연산을 위한 새로운 VOUCH 인스트럭션을 제안하여 스마트 컨트랙트 서명 검증의 효율성과 보안을 개선하고자 하는 초기 단계의 제안입니다.

**리서치 앵글:** 계정 추상화 및 서명 검증 효율화와 연관되어 있어 향후 Aave나 Morpho 같은 대형 DeFi 프로토콜의 가스 최적화 및 사용자 본인 인증 구조에 중기적인 영향을 미칠 수 있습니다.

## 원문 미리보기
<p>Discussion topic for <a href="https://github.com/ethereum/EIPs/pull/12965" rel="noopener nofollow ugc">EIP-8565</a></p>
<h4><a name="p-79076-update-log-1" class="anchor" href="https://ethereum-magicians.org#p-79076-update-log-1" aria-label="Heading link"></a>Update Log</h4>
<ul>
<li>2026-10-20: <a href="https://github.com/ethereum/EIPs/pull/12965" rel="noopener nofollow ugc">initial draft</a></li>
</ul>
<h4><a name="p-79076-external-reviews-2" class="anchor" href="https://ethereum-magicians.org#p-79076-external-reviews-2" aria-label="Heading link"></a>External Reviews</h4>
<p>None as of 202