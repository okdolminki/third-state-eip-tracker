---
source: "Ethereum Research"
source_type: research
title: "I restored the right key. Where is my smart account?"
author: ""
pub_date: "Fri, 18 Dec 2026 12:53:21 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-19
sources:
  - "https://ethresear.ch/t/i-restored-the-right-key-where-is-my-smart-account/26469"
---
# I restored the right key. Where is my smart account?

> 출처: [Ethereum Research](https://ethresear.ch/t/i-restored-the-right-key-where-is-my-smart-account/26469)  |  Fri, 18 Dec 2026 12:53:21 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 스마트 계정 배포 전 자금이 전송된 경우, 지갑 복구 시 팩토리 변경으로 인해 자산 조회가 불가능해지는 계정 추상화(EIP-7702 등) 관련 UX 및 복구 한계점 분석

**리서치 앵글:** 계정 추상화(EIP-7702) 도입에 따른 스마트 지갑 팩토리 파편화와 사용자 자산 복구 UX 문제를 다루므로 Third State의 핵심 리서치 테마에 직결됩니다.

## 원문 미리보기
<p>Alice gives a friend a fresh smart account address and receives ETH. She loses her phone before the account contract is deployed.</p>
<p>She restores her phrase in another wallet. It derives the right key, checks the right chain and shows a zero balance.</p>
<p>A smart account’s address can depend on the factory that will deploy it. The transfer is visible, but there’s no deployment event linking the address to Alice’s key.</p>
<p><strong>As more wallets ship their own factories and existing factories get replaced, how will a restoring wallet know which ones to try?</strong></p>
<p>Even one