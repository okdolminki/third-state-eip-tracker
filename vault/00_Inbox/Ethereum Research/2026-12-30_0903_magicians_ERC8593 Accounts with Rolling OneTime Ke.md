---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8593: Accounts with Rolling One-Time Keys"
author: ""
pub_date: "Tue, 29 Dec 2026 21:06:41 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-30
sources:
  - "https://ethereum-magicians.org/t/erc-8593-accounts-with-rolling-one-time-keys/31026"
---
# ERC-8593: Accounts with Rolling One-Time Keys

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8593-accounts-with-rolling-one-time-keys/31026)  |  Tue, 29 Dec 2026 21:06:41 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 해시 기반 일회용 키를 사용하는 스마트 계정 표준인 ERC-8593 초안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트 컨트랙트 지갑의 보안성과 사용자 경험 개선에 중기적인 영향을 미칠 수 있습니다.

## 원문 미리보기
<p>Discussion thread for a draft ERC: Accounts with Rolling One-Time Keys.</p>
<p>PR: <a href="https://github.com/ethereum/ERCs/pull/2440" class="inline-onebox" rel="noopener nofollow ugc">Add ERC: Accounts with Rolling One-Time Keys by artemmartyhin · Pull Request #2440 · ethereum/ERCs · GitHub</a></p>
<p>Short hash-based signatures are one-time: a key that signs two different messages is broken. A smart account can still use them if every transaction installs the next key. A few projects already do this, each in its own way. This ERC writes down the part they share, without fixing a signatur