---
source: "Ethereum Research"
source_type: research
title: "A plausible, much faster path towards PQ-EL key rotation exists. And here's what it'll cost us"
author: ""
pub_date: "Sun, 06 Dec 2026 18:40:03 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethresear.ch/t/a-plausible-much-faster-path-towards-pq-el-key-rotation-exists-and-heres-what-itll-cost-us/26356"
---
# A plausible, much faster path towards PQ-EL key rotation exists. And here's what it'll cost us

> 출처: [Ethereum Research](https://ethresear.ch/t/a-plausible-much-faster-path-towards-pq-el-key-rotation-exists-and-heres-what-itll-cost-us/26356)  |  Sun, 06 Dec 2026 18:40:03 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** SETCODEFROM과 프레임 내 키 회전을 비교 분석하여 이더리움 계정의 양자 저항(PQ) 키 회전으로 가는 더 빠르고 실현 가능한 경로를 제시합니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 보안 인프라 측면에서 Third State의 핵심 리서치 테마와 직접적으로 연관됩니다.

## 원문 미리보기
<p><strong>A deep analysis of SETCODEFROM vs. key rotation embedded within frames.</strong></p>
<p><em>Thanks to Ben, Colin, Jochem and Toni for the discussions on this topic that lead here</em></p>
<p>I’m one of the four authors of <a href="https://eips.ethereum.org/EIPS/eip-8298" rel="noopener nofollow ugc">SETCODEFROM</a>, and for months I’ve argued that it’s how an Ethereum account should leave its ECDSA key behind: <a href="https://cperezz.github.io/articles/setcodefrom-account-modes/" rel="noopener nofollow ugc">what it opens up</a>, <a href="https://cperezz.github.io/articles/setcodefro