---
source: "Ethereum Research"
source_type: research
title: "Binding a one-time stealth address to a pre-registered PQ commitment: two constructions, and what an SLH-DSA backup path costs on a 7702 delegate"
author: ""
pub_date: "Sun, 06 Dec 2026 13:22:50 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353"
---
# Binding a one-time stealth address to a pre-registered PQ commitment: two constructions, and what an SLH-DSA backup path costs on a 7702 delegate

> 출처: [Ethereum Research](https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353)  |  Sun, 06 Dec 2026 13:22:50 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** EIP-7702 위임 환경에서 양자 저항(PQ) 커밋먼트와 스텔스 주소를 결합하는 두 가지 구조와 SLH-DSA 백업 경로의 가스 비용을 분석한 연구입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트컨트랙트 지갑의 보안성과 기관 DeFi 도입을 위한 장기적 양자 보안 인프라 관점에서 시사점이 있습니다.

## 원문 미리보기
<p>Thanks in advance to anyone who checks the arguments and numbers below. Errors are mine and I will correct them in public with a date.</p>
<p>Nothing here is a finished spec, and nothing in section 4 or 5 has been implemented beyond what section 2 reports.</p>
<p><strong>Disclosure.</strong> ERC-8441 (schemeId 3) is by namnc. I am not an author. I maintain an independent TypeScript implementation of it (erc8441-ts), and I wrote the gas experiment in section 2. ERC-8810 is by z0r0z. The SLH-DSA verifier I measured is glaux, by bernalli. Neither erc8441-ts nor the experiment has had an indepe