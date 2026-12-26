---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-XXXX: Follower Accounts"
author: ""
pub_date: "Fri, 25 Dec 2026 20:43:41 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-26
sources:
  - "https://ethereum-magicians.org/t/erc-xxxx-follower-accounts/30963"
---
# ERC-XXXX: Follower Accounts

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-xxxx-follower-accounts/30963)  |  Fri, 25 Dec 2026 20:43:41 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 홈 체인의 키 스토어에 의존하여 멀티체인 보안을 동기화하고 개인키 유출 시 미사용 체인에서의 공격을 원천 차단하는 'Follower Accounts' ERC 표준 제안

**리서치 앵글:** 계정 추상화(EIP-7702) 및 멀티체인 환경에서의 기관 자산 보호와 사용자 경험 개선에 직접적인 영향을 미치는 핵심 인프라 제안입니다.

## 원문 미리보기
<p>this is a new ERC for one case: your first key leaks, you replace it on one chain, and the old key can still create your account on every chain you haven’t used yet.</p>
<p>a follower is a smart account with no key of its own. it names one home account on another chain and copies the keys that the home account holds in the EIP-8571 keystore. anyone can bring it a newer copy with a sync. a follower that was never synced accepts no key, so a leaked old key gets nothing by deploying it on a new chain. a key that’s removed at home stops working with the next sync.</p>
<p>PR: <a href="https://gi