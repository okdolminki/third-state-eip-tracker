---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Encrypt The Mempool #13, December 9, 2026"
author: ""
pub_date: "Tue, 01 Dec 2026 18:27:16 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-02
sources:
  - "https://ethereum-magicians.org/t/encrypt-the-mempool-13-december-9-2026/30574"
---
# Encrypt The Mempool #13, December 9, 2026

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/encrypt-the-mempool-13-december-9-2026/30574)  |  Tue, 01 Dec 2026 18:27:16 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** EIP-8491(LUCID 키 발행자 우선순위 목록)과 합의 레이어 암호화 멤풀(EIP-8184) 연계 현황을 다루는 13차 정례 회의 안건입니다.

**리서치 앵글:** 프로토콜 레벨의 암호화 멤풀 도입은 Uniswap 등 주요 DEX의 프론트러닝 방지 및 MEV 가치 포착 구조를 재편할 수 있어 MEV 리서치 테마와 연관성이 높습니다.

## 원문 미리보기
<h3><a name="p-77618-agenda-1" class="anchor" href="https://ethereum-magicians.org#p-77618-agenda-1" aria-label="Heading link"></a>Agenda</h3>
<ul>
<li>EIP-8491: LUCID Key Publisher Priority Lists (<a href="https://github.com/ethereum/EIPs/pull/12646">ethereum/EIPs#12646</a>, merged 2026-11-23, <a class="mention" href="https://ethereum-magicians.org/u/jannikluhn">@jannikluhn</a>). Walkthrough and how it fits with EIP-8184.</li>
<li><a href="https://github.com/ethereum/consensus-specs/pull/5403">ethereum/consensus-specs#5403</a>: Add encrypted mempool (EIP-8184) (draft, no updates since 2026-09