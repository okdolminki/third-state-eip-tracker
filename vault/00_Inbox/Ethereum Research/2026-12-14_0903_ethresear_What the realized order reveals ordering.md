---
source: "Ethereum Research"
source_type: research
title: "What the realized order reveals: ordering leakage in encrypted mempools"
author: ""
pub_date: "Sun, 13 Dec 2026 13:20:58 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-14
sources:
  - "https://ethresear.ch/t/what-the-realized-order-reveals-ordering-leakage-in-encrypted-mempools/26419"
---
# What the realized order reveals: ordering leakage in encrypted mempools

> 출처: [Ethereum Research](https://ethresear.ch/t/what-the-realized-order-reveals-ordering-leakage-in-encrypted-mempools/26419)  |  Sun, 13 Dec 2026 13:20:58 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 암호화된 멤풀에서 거래 내용이 공개되기 전인 '주문 및 포함 세트' 자체의 노출이 프라이버시에 미치는 취약성을 분석한 논문입니다.

**리서치 앵글:** MEV 및 L2 확장성 영역에서 프라이버시 보호 멤풀 설계와 오더링 구조를 분석하는 데 시사점을 줍니다.

## 원문 미리보기
<p>Hi all,</p>
<p>This is the full version of my WPPT 2026 talk (1st Workshop on Privacy-Preserving Technologies, co-located with Asiacrypt 2026). It is about a gap that every encrypted-mempool design shares. Contents stay hidden until the order is fixed, and every privacy definition I know of stops at that point. Nobody asks what the <strong>inclusion set and the order themselves</strong> reveal once they are fixed, before anything opens.</p>
<p>Paper (PDF):<br>
<a class="attachment" href="https://ethresear.ch/uploads/short-url/9jnFk3c11u6oZK6mZeilwcJPHPt.pdf">olr-eprint.pdf</a> (447.4 KB)</p