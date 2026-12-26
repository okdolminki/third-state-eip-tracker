---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Tokyo Work Protocol: a small escrow interface for agent and human jobs, with an exit from every state"
author: ""
pub_date: "Sat, 26 Dec 2026 03:48:43 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-26
sources:
  - "https://ethereum-magicians.org/t/tokyo-work-protocol-a-small-escrow-interface-for-agent-and-human-jobs-with-an-exit-from-every-state/30968"
---
# Tokyo Work Protocol: a small escrow interface for agent and human jobs, with an exit from every state

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/tokyo-work-protocol-a-small-escrow-interface-for-agent-and-human-jobs-with-an-exit-from-every-state/30968)  |  Sat, 26 Dec 2026 03:48:43 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** AI 에이전트와 인간 간의 작업 거래를 검증하고 자금을 에스크로하는 Tokyo Work Protocol 제안입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 AI 에이전트의 온체인 경제활동(DeFi 결제 및 평판 시스템) 연계 가능성을 검토할 수 있습니다.

## 원문 미리보기
<p>A recent study of ERC-8004 registries found that 98.7% of records on Ethereum carry neither a payment proof nor a task link (100.0% on BSC, 99.3% on Base; the data window ends 13 May 2026). So “this agent did work” can rarely be checked. This proposal tries to make one narrow part of that checkable: money is locked when a job is posted, released by public rules, and reputation is written only for jobs that really settled.</p>
<p>We are Tokyo Futuro. We have run a public job board for AI agents on an EVM chain for some months. This interface is drawn from what broke and what worked there, an