---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "PQ Stealth Key Derivation: m/5564/schemeId/role/index (draft ERC)"
author: ""
pub_date: "Tue, 15 Dec 2026 17:51:43 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-16
sources:
  - "https://ethereum-magicians.org/t/pq-stealth-key-derivation-m-5564-schemeid-role-index-draft-erc/30792"
---
# PQ Stealth Key Derivation: m/5564/schemeId/role/index (draft ERC)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/pq-stealth-key-derivation-m-5564-schemeid-role-index-draft-erc/30792)  |  Tue, 15 Dec 2026 17:51:43 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 스마트 계정 및 지갑의 포스트 퀀텀(양자 저항) 보안 표준화를 위한 새로운 키 유도 방식(ERC-8441 연계) 초안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트 컨트랙트 지갑의 양자 보안 전환은 향후 기관 DeFi 도입과 커버리지 프로토콜의 인프라 보안에 직접적인 영향을 미칩니다.

## 원문 미리보기
<p>Hi all,</p>
<p>I am Sirius, an independent ERC-8441 implementer and reviewer (erc8441-ts). I am not an author of ERC-8441 or ERC-8517. This is a new proposal of my own, and I would like review before I open a pr to ethereum/ERCs.</p>
<p>Why now</p>
<p>The PQAI community call of 15 December ( <a href="https://github.com/ethereum/pm/issues/2343" class="inline-onebox" rel="noopener nofollow ugc">PQAI Community Call: App and Wallet Impact, December 15, 2026 · Issue #2343 · ethereum/pm · GitHub</a> ) discussed a standard PQ keystore and derivation for smart accounts, with SLIP-10 plus an algorit