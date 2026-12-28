---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Matching ERC-7540 claims to request IDs in a batch"
author: ""
pub_date: "Mon, 28 Dec 2026 11:05:55 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-28
sources:
  - "https://ethereum-magicians.org/t/matching-erc-7540-claims-to-request-ids-in-a-batch/30996"
---
# Matching ERC-7540 claims to request IDs in a batch

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/matching-erc-7540-claims-to-request-ids-in-a-batch/30996)  |  Mon, 28 Dec 2026 11:05:55 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** ERC-7540 볼트에서 단일 트랜잭션 내 다수의 예치/상환 요청 ID와 청구 이벤트 간의 매칭 모호성 문제를 다루고 있습니다.

**리서치 앵글:** LST/LRT 구조 및 계정 추상화 관련 볼트 표준의 자산 회수 메커니즘 분석에 기여합니다.

## 원문 미리보기
<p>Suppose a vault emits these two events in one transaction.</p>
<pre data-code-wrap="solidity"><code class="lang-solidity">Deposit(C, Alice, 30, 30)
Deposit(C, Bob,   30, 30)
</code></pre>
<p>Controller <code>C</code> started with 40 assets claimable under request ID 7 and another 40 under ID 9. Both settle at one share per asset. After the transaction, each ID has 10 assets left.</p>
<p><strong>Which request funded Alice’s shares?</strong></p>
<p>In one local test, <code>C</code> claimed from 9 for Alice, then from 7 for Bob. A second run started from the same state and swapped only the IDs