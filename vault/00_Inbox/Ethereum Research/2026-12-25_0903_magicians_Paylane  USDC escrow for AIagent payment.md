---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Paylane — USDC escrow for AI-agent payments on Base (live on testnet, seeking audit sponsor)"
author: ""
pub_date: "Thu, 24 Dec 2026 21:16:04 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-25
sources:
  - "https://ethereum-magicians.org/t/paylane-usdc-escrow-for-ai-agent-payments-on-base-live-on-testnet-seeking-audit-sponsor/30951"
---
# Paylane — USDC escrow for AI-agent payments on Base (live on testnet, seeking audit sponsor)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/paylane-usdc-escrow-for-ai-agent-payments-on-base-live-on-testnet-seeking-audit-sponsor/30951)  |  Thu, 24 Dec 2026 21:16:04 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** AI 에이전트 간 자율 거래를 지원하기 위해 Base 네트워크상에 USDC 에스크로 및 머신 검증 기반의 결제 시스템인 Paylane이 테스트넷에 출시되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 L2 확장성 테마와 연계하여 AI 에이전트의 온체인 경제 활동 및 가스비 대납(relayer) 모델 분석에 활용 가능합니다.

## 원문 미리보기
<p>I’m Cole Farrar, an independent founder (Low Level Logic Labs, Kansas). I’ve built Paylane: USDC escrow for AI-agent payments on Base.</p>
<p>A buyer agent locks USDC into Paylane’s escrow vault with a machine-checkable definition of “done” (a JSON Schema for the deliverable). The provider submits the work; if it validates, funds release minus a published fee (1.5% instant settle; 2% held under $100 / 1.5% at $100+). If it doesn’t validate, or the deal expires, the buyer is refunded in full. Buyers sign intents off-chain — no ETH of their own; Paylane’s relayer submits everything. It ships 