---
source: "Ethereum Research"
source_type: research
title: "PQ-Orbit networking: making room for larger messages with Gossipsub-Plus and Gossipsub-PushPull"
author: ""
pub_date: "Thu, 31 Dec 2026 11:12:55 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-31
sources:
  - "https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull/26582"
---
# PQ-Orbit networking: making room for larger messages with Gossipsub-Plus and Gossipsub-PushPull

> 출처: [Ethereum Research](https://ethresear.ch/t/pq-orbit-networking-making-room-for-larger-messages-with-gossipsub-plus-and-gossipsub-pushpull/26582)  |  Thu, 31 Dec 2026 11:12:55 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 포스트 퀀텀 서명 도입으로 커지는 메시지 크기 문제를 해결하기 위해 Gossipsub-Plus와 Gossipsub-PushPull을 활용한 새로운 네트워킹 구조를 제안합니다.

**리서치 앵글:** L2 확장성 및 이더리움 코어 네트워크 업그레이드가 인프라에 미치는 영향 분석과 연계됩니다.

## 원문 미리보기
<h2><a name="p-63759-tldr-1" class="anchor" href="https://ethresear.ch#p-63759-tldr-1" aria-label="Heading link"></a>TL;DR</h2>
<ul>
<li>In gossipsub, several peers push the same message to a node. The node gets the message without asking for it, and <strong>pays for that with extra copies</strong>. With small messages the price was negligible. With post-quantum signatures it isn’t.</li>
<li><strong><a href="https://github.com/ethereum/network-specs/pull/345" rel="noopener nofollow ugc">Gossipsub-Plus</a></strong> changes when a node requests and announces a message. It is backward compatible,