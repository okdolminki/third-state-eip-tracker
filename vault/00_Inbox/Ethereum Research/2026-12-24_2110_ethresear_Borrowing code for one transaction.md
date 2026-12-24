---
source: "Ethereum Research"
source_type: research
title: "Borrowing code for one transaction"
author: ""
pub_date: "Thu, 24 Dec 2026 06:31:59 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethresear.ch/t/borrowing-code-for-one-transaction/26534"
---
# Borrowing code for one transaction

> 출처: [Ethereum Research](https://ethresear.ch/t/borrowing-code-for-one-transaction/26534)  |  Thu, 24 Dec 2026 06:31:59 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8141 및 EIP-7851을 기반으로 EOA가 단일 트랜잭션 내에서 스마트 컨트랙트 코드를 일시 차용하여 양자 내성 등으로 마이그레이션하는 메커니즘을 다룹니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 연장선에서 EOA의 임시 코드 위임 및 양자 내성 스마트 계정으로의 원활한 전환 메커니즘을 분석하는 데 유용합니다.

## 원문 미리보기
<h1><a name="p-63640-borrowing-code-for-one-transaction-1" class="anchor" href="https://ethresear.ch#p-63640-borrowing-code-for-one-transaction-1" aria-label="Heading link"></a><strong>Borrowing code for one transaction</strong></h1>
<p><em>This is a follow-up to “<a href="https://ethresear.ch/t/no-need-to-move-out-from-eoa-to-pq-in-one-transaction/26495">No need to move out: from EOA to PQ in one transaction</a>”, based on <a href="https://eips.ethereum.org/EIPS/eip-8141">EIP-8141</a> and <a href="https://eips.ethereum.org/EIPS/eip-7851">EIP-7851</a>.</em></p>
<p>The previous post introduced 