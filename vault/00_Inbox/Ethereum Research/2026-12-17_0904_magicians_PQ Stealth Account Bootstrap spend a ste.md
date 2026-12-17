---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "PQ Stealth Account Bootstrap: spend a stealth address with one frame transaction (draft ERC)"
author: ""
pub_date: "Wed, 16 Dec 2026 16:40:00 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-17
sources:
  - "https://ethereum-magicians.org/t/pq-stealth-account-bootstrap-spend-a-stealth-address-with-one-frame-transaction-draft-erc/30803"
---
# PQ Stealth Account Bootstrap: spend a stealth address with one frame transaction (draft ERC)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/pq-stealth-account-bootstrap-spend-a-stealth-address-with-one-frame-transaction-draft-erc/30803)  |  Wed, 16 Dec 2026 16:40:00 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8141 프레임 트랜잭션을 활용하여 단일 프레임으로 스텔스 주소를 사용할 수 있는 양자 저항(PQ) 스텔스 계정 부트스트랩 ERC 초안 제안.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 최신 프로토콜 업그레이드와 연계된 양자 저항(PQ) 보안 아키텍처 관점에서 주목해야 합니다.

## 원문 미리보기
<p>This is a new proposal of my own.</p>
<p>It turns candidate B from my ethresear.ch post of 6 December (<a href="https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353" rel="noopener nofollow ugc">https://ethresear.ch/t/binding-a-one-time-stealth-address-to-a-pre-registered-pq-commitment-two-constructions-and-what-an-slh-dsa-backup-path-costs-on-a-7702-delegate/26353</a>) into an ERC, now that Hegotá devnet-0 runs EIP-8141 frame transactions with leanSPHINCS proof frames. It 