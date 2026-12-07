---
source: "Ethereum Research"
source_type: research
title: "In-place account migration leaves ECDSA authority alive in tokens, Seaport and Safe: a behavioral census"
author: ""
pub_date: "Sun, 06 Dec 2026 23:30:04 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358"
---
# In-place account migration leaves ECDSA authority alive in tokens, Seaport and Safe: a behavioral census

> 출처: [Ethereum Research](https://ethresear.ch/t/in-place-account-migration-leaves-ecdsa-authority-alive-in-tokens-seaport-and-safe-a-behavioral-census/26358)  |  Sun, 06 Dec 2026 23:30:04 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-7702 스타일의 계정 마이그레이션 이후에도 대다수 토큰, Seaport, Safe 등에서 기존 ECDSA 서명이 여전히 유효하게 작동하는 보안 취약성 및 행동 양상 분석

**리서치 앵글:** 계정 추상화(EIP-7702) 도입 시 커버리지 프로토콜들의 보안 리스크 및 마이그레이션 호환성 분석에 직결됨

## 원문 미리보기
<p><strong>TL;DR</strong></p>
<ul>
<li>If a quantum-vulnerable account migrates by getting code (EIP-7702-style delegation, <code>SETCODEFROM</code>, or a successor-code scheme), its old ECDSA key keeps working inside any contract that calls <code>ecrecover</code> without checking for code. I tested which contracts do.</li>
<li>Of 406 permit-capable tokens among the 3,000 most active, 359 accept a valid ECDSA signature from an account with code. That is $96.2B of $103.5B market cap once USDC is set aside (93%). Only 21 refuse, and USDC is $45.8B of that.</li>
<li>Seaport 1.5 and 1.6 and Safe 1