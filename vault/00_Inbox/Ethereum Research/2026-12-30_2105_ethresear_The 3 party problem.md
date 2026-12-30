---
source: "Ethereum Research"
source_type: research
title: "The 3 party problem"
author: ""
pub_date: "Wed, 30 Dec 2026 09:09:29 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-30
sources:
  - "https://ethresear.ch/t/the-3-party-problem/26578"
---
# The 3 party problem

> 출처: [Ethereum Research](https://ethresear.ch/t/the-3-party-problem/26578)  |  Wed, 30 Dec 2026 09:09:29 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** 독립 개발자의 코드가 플랫폼 규칙을 준수하는지 기계 검증 가능한 증명으로 대체하여, Morpho Blue와 같은 개방형 플랫폼의 신뢰 및 보안 문제를 해결하는 방안을 다룹니다.

**리서치 앵글:** Morpho 등 커버리지 프로토콜의 무허가 마켓 생성 및 리스크 관리 구조 개선에 직접적인 시사점을 제공합니다.

## 원문 미리보기
<p><strong>TLDR</strong>: A platform that runs code from independent developers can publish a machine-checkable rule in place of an allowlist. A developer proves that their code keeps the rule; anyone checks the proof in seconds.</p>
<h2><a name="p-63753-the-problem-1" class="anchor" href="https://ethresear.ch#p-63753-the-problem-1" aria-label="Heading link"></a>The problem</h2>
<p>A platform sets the rules, an independent developer writes the code, a user carries the consequences.</p>
<p>Example: on Morpho Blue anyone can create a market for a new token. One assumption about that token lives 