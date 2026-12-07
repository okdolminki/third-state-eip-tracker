---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8547: Post-Quantum Agent Attestations"
author: ""
pub_date: "Sun, 06 Dec 2026 19:58:13 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethereum-magicians.org/t/erc-8547-post-quantum-agent-attestations/30655"
---
# ERC-8547: Post-Quantum Agent Attestations

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8547-post-quantum-agent-attestations/30655)  |  Sun, 06 Dec 2026 19:58:13 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** ERC-8547은 에이전트의 이력 증명 한계를 극복하기 위해 포스트 퀀텀 에이전트 증명(Post-Quantum Agent Attestations) 표준을 논의하는 토론 스레드입니다.

**리서치 앵글:** 계정 추상화 및 에이전트 기반 인프라 도입과 연계하여 기관 DeFi 및 스마트 지갑 생태계에 미칠 잠재적 영향을 분석할 필요가 있습니다.

## 원문 미리보기
<p>Discussion thread for <a href="https://github.com/ethereum/ERCs/pull/2319" rel="noopener nofollow ugc">ERC-8547</a>, a companion to ERC-8004. It was first raised in the <a href="https://ethereum-magicians.org/t/erc-8004-trustless-agents/25098/484">ERC-8004 thread</a>, and this topic replaces that as <code>discussions-to</code>.</p>
<p><strong>Problem.</strong> ERC-8004 gives agents identity, reputation and validation hooks, but no standard way for an agent to prove its own history. Logs served by an operator can be edited after the fact, and anything signed with the agent’s ECDSA keys depen