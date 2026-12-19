---
source: "Ethereum Research"
source_type: research
title: "SLH-DSA Capability Fragments: delegated spending classes inside standard FIPS 205 signatures"
author: ""
pub_date: "Fri, 18 Dec 2026 16:52:28 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-19
sources:
  - "https://ethresear.ch/t/slh-dsa-capability-fragments-delegated-spending-classes-inside-standard-fips-205-signatures/26471"
---
# SLH-DSA Capability Fragments: delegated spending classes inside standard FIPS 205 signatures

> 출처: [Ethereum Research](https://ethresear.ch/t/slh-dsa-capability-fragments-delegated-spending-classes-inside-standard-fips-205-signatures/26471)  |  Fri, 18 Dec 2026 16:52:28 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 단일 SLH-DSA 공개키 하에서 추가적인 온체인 등록 없이 여러 위임자(세션 키, 에이전트, 디바이스)가 독립적인 서명 권한을 가질 수 있도록 하는 표준 FIPS 205 서명 기반의 'capability fragments' 기법을 제안합니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트 컨트랙트 지갑의 세션 키 구조 개선에 중기적인 영향을 줄 수 있는 암호학적 연구입니다.

## 원문 미리보기
<h2><a name="p-63515-summary-1" class="anchor" href="https://ethresear.ch#p-63515-summary-1" aria-label="Heading link"></a>Summary</h2>
<p>I describe a way to give many delegates (session keys, agents, devices) independent signing authority under a single SLH-DSA-SHA2-128s public key, such that:</p>
<ul>
<li>every delegate signature is an ordinary 7,856-byte FIPS 205 signature that the unmodified on-chain verifier accepts;</li>
<li>the contract can derive, from the signature itself, which delegate (“fragment”) produced it;</li>
<li>no fragment needs its own on-chain registration.</li>
</ul>
<p