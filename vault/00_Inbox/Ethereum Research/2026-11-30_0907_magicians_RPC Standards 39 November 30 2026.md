---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "RPC Standards #39, November 30, 2026"
author: ""
pub_date: "Sun, 29 Nov 2026 21:25:41 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-11-30
sources:
  - "https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552"
---
# RPC Standards #39, November 30, 2026

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/rpc-standards-39-november-30-2026/30552)  |  Sun, 29 Nov 2026 21:25:41 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 이더리움 실행 API에서 출금 금액, 권한 부여 chainId 및 nonce의 데이터 타입 표준화 및 정리 작업이 승인됨.

**리서치 앵글:** 이더리움 실행 API의 데이터 타입 표준화는 EIP-7702와 같은 계정 추상화 구현 및 L2 확장성을 위한 핵심 인프라 개선에 기여함.

## 원문 미리보기
<h3><a name="p-77489-agenda-1" class="anchor" href="https://ethereum-magicians.org#p-77489-agenda-1" aria-label="Heading link"></a>Agenda</h3>
<p>Approved cleanups</p>
<ul>
<li><a href="https://github.com/ethereum/execution-apis/pull/1013" class="inline-onebox">Type the withdrawal amount as uint64 by tcoratger · Pull Request #1013 · ethereum/execution-apis · GitHub</a></li>
<li><a href="https://github.com/ethereum/execution-apis/pull/1015" class="inline-onebox">Type the authorization chainId and nonce as uint256 and uint64 by tcoratger · Pull Request #1015 · ethereum/execution-apis · GitHub</a