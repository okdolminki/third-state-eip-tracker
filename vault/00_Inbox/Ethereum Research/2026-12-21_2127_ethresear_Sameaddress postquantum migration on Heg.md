---
source: "Ethereum Research"
source_type: research
title: "Same-address post-quantum migration on Hegotá (EIP-7851, EIP-8151, EIP-8565, EIP-8141 and EIP-8563)"
author: ""
pub_date: "Mon, 21 Dec 2026 08:34:58 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-21
sources:
  - "https://ethresear.ch/t/same-address-post-quantum-migration-on-hegota-eip-7851-eip-8151-eip-8565-eip-8141-and-eip-8563/26490"
---
# Same-address post-quantum migration on Hegotá (EIP-7851, EIP-8151, EIP-8565, EIP-8141 and EIP-8563)

> 출처: [Ethereum Research](https://ethresear.ch/t/same-address-post-quantum-migration-on-hegota-eip-7851-eip-8151-eip-8565-eip-8141-and-eip-8563/26490)  |  Mon, 21 Dec 2026 08:34:58 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 헤고타(Hegotá) 업그레이드에서 주소 변경 없이 포스트 퀀텀 서명(SLH-DSA)으로 EOA를 마이그레이션하는 시뮬레이션 결과와 가스 비용을 분석한 연구입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 포스트 퀀텀 보안 전환 테마와 연관되어 향후 이더리움 계정 구조 변화에 중기적인 영향을 미칠 수 있습니다.

## 원문 미리보기
<p>I simulated retiring the signing key of an externally owned account (EOA) without changing its address. In one transaction, the account verified possession of two replacement keys and checked a test spend signed by both before the switch. Verifying all four SLH-DSA signatures and completing the migration cost an estimated <strong>4,112,212 gas before refunds</strong>. The implementation is unaudited, and I have no live Hegotá devnet migration result as of Dec 21, 2026.</p>
<p>Recent resource estimates make the motivation concrete. In December 2026, Khattar, Zalcman, Ekerå, Babbush, and Gidn