---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Draft ERC: AI Cell Completeness Framework (ACCF) - a verifiable, expiring state of AI units across infrastructure, protocol and economic conditions, with rules for how it survives change"
author: ""
pub_date: "Sat, 28 Nov 2026 13:16:19 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-11-29
sources:
  - "https://ethereum-magicians.org/t/draft-erc-ai-cell-completeness-framework-accf-a-verifiable-expiring-state-of-ai-units-across-infrastructure-protocol-and-economic-conditions-with-rules-for-how-it-survives-change/30539"
---
# Draft ERC: AI Cell Completeness Framework (ACCF) - a verifiable, expiring state of AI units across infrastructure, protocol and economic conditions, with rules for how it survives change

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/draft-erc-ai-cell-completeness-framework-accf-a-verifiable-expiring-state-of-ai-units-across-infrastructure-protocol-and-economic-conditions-with-rules-for-how-it-survives-change/30539)  |  Sat, 28 Nov 2026 13:16:19 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** ACCF는 AI 에이전트 등 독립적으로 작동하는 AI 시스템이 특정 조건 하에 '셀-완전(cell-complete)'하다고 정의하는 프레임워크를 제안하는 초안 ERC입니다.

**리서치 앵글:** AI 에이전트의 온체인 신원 및 권한 관리가 필요한 계정 추상화(EIP-7702)와 밀접하게 연관되며, 기관 DeFi 도입 시 AI 활용의 기반이 될 수 있습니다.

## 원문 미리보기
<p>This topic is the discussion thread for a draft ERC, <strong>AI Cell Completeness Framework (ACCF)</strong>.</p>
<h2><a name="p-77419-summary-1" class="anchor" href="https://ethereum-magicians.org#p-77419-summary-1" aria-label="Heading link"></a>Summary</h2>
<p>ACCF defines when an AI unit, which may be an agent, a robot or another independently acting AI system, is <strong>cell-complete</strong>: under a declared boundary, declared duties, a committed configuration, a named profile and at a stated time, it meets three sets of requirements together.</p>
<ul>
<li><strong>Infrastructure</stro