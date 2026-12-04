---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Draft ERC: Content-Addressed Proof Verifier Registry"
author: ""
pub_date: "Fri, 04 Dec 2026 08:15:47 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-04
sources:
  - "https://ethereum-magicians.org/t/draft-erc-content-addressed-proof-verifier-registry/30598"
---
# Draft ERC: Content-Addressed Proof Verifier Registry

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/draft-erc-content-addressed-proof-verifier-registry/30598)  |  Fri, 04 Dec 2026 08:15:47 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 증명 검증자 레지스트리를 표준화하여 가스, 실패 처리, 검증자 선택 문제를 해결하는 새로운 Draft ERC가 제안되었습니다.

**리서치 앵글:** EIP-7702 위임 계정과 연계된 검증자 레지스트리 표준으로, EigenLayer 및 L2 확장성 영역의 영지식 증명(ZK) 활용을 가속화할 수 있습니다.

## 원문 미리보기
<p>Contracts that pay, complete jobs or write reputation on the strength of a succinct proof keep asking the same three questions: which verifier, with how much gas, and what a failure means. This draft ERC proposes one answer to each.</p>
<p><strong>What it defines</strong></p>
<ol>
<li><strong>A verifier registry with no owner.</strong> An entry’s identifier is a hash of what will run: the code hashes of a proof-system adapter and of the verifier it drives, the verifying-key hash, the statement’s shape and the gas the check is given. Entries never change. EIP-7702 delegated accounts are refu