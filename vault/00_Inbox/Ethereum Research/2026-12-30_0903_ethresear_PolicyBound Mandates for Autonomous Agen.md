---
source: "Ethereum Research"
source_type: research
title: "Policy-Bound Mandates for Autonomous Agents: Commitment-Backed Spend Caps, Payee-Bound Allowlists, and Epoch Kill-Switches"
author: ""
pub_date: "Tue, 29 Dec 2026 13:01:37 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-30
sources:
  - "https://ethresear.ch/t/policy-bound-mandates-for-autonomous-agents-commitment-backed-spend-caps-payee-bound-allowlists-and-epoch-kill-switches/26575"
---
# Policy-Bound Mandates for Autonomous Agents: Commitment-Backed Spend Caps, Payee-Bound Allowlists, and Epoch Kill-Switches

> 출처: [Ethereum Research](https://ethresear.ch/t/policy-bound-mandates-for-autonomous-agents-commitment-backed-spend-caps-payee-bound-allowlists-and-epoch-kill-switches/26575)  |  Tue, 29 Dec 2026 13:01:37 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 자율 에이전트의 지출 권한 제어를 위해 커밋 기반 지출 한도, 수금자 허용 목록, 에폭 킬 스위치를 갖춘 정책 구속형 볼트 구조를 제안하는 연구입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 ERC-4337 모듈과 연계하여, 향후 기관 DeFi 및 자율 에이전트 도입 시 필수적인 보안 정책 표준 수립에 직결됩니다.

## 원문 미리보기
<h2><a name="p-63743-abstract-1" class="anchor" href="https://ethresear.ch#p-63743-abstract-1" aria-label="Heading link"></a>Abstract</h2>
<p>An autonomous agent that pays for services needs spending authority, and that authority needs a bound. Today the bound is usually enforced by the account’s own code (session keys, ERC-4337 modules, ERC-7710 delegations), and the policy behind it is usually public. This post describes a small vault in which an owner gives an agent a <strong>mandate</strong>: a committed spending policy with per-payment, daily and per-epoch caps, an allowlist of payees, an