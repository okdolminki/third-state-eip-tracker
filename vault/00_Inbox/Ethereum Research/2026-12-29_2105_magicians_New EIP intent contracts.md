---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "New EIP: intent contracts"
author: ""
pub_date: "Tue, 29 Dec 2026 07:36:29 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-29
sources:
  - "https://ethereum-magicians.org/t/new-eip-intent-contracts/31015"
---
# New EIP: intent contracts

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/new-eip-intent-contracts/31015)  |  Tue, 29 Dec 2026 07:36:29 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 스마트컨트랙트의 코드 자체가 아닌 불변의 규칙을 커밋하여 코드가 변경되어도 규칙을 위반하지 않도록 보장하는 새로운 의도(Intent) 기반 컨트랙트 EIP 제안

**리서치 앵글:** 계정 추상화(EIP-7702) 및 인텐트 기반 프로토콜의 보안성과 업그레이더빌리티 구조 개선에 직접적인 영향을 미칠 수 있는 핵심 리서치 주제입니다.

## 원문 미리보기
<p>Discussion topic for EIP-XXXX (there is no number and no PR yet, I’d like some feedback on the idea before I write it up)</p>
<p><strong>the idea</strong></p>
<p>today a contract commits to its code. so either the code can never change and a bug stays there forever, or an admin can change it to anything which might even be something the users didn’t agree with.</p>
<p>I’m proposing a way a contract to commit to its rules instead. the code can be swapped, but the protocol checks the result of every call against rules that can never change, and undoes the call if it breaks one.</p>
<p>I expla