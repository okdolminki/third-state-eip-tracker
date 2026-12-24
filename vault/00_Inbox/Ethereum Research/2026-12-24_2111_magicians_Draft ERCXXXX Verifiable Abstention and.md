---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Draft ERC-XXXX: Verifiable Abstention and Evidence Binding — feedback and co-authors welcome"
author: ""
pub_date: "Thu, 24 Dec 2026 08:14:39 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939"
---
# Draft ERC-XXXX: Verifiable Abstention and Evidence Binding — feedback and co-authors welcome

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939)  |  Thu, 24 Dec 2026 08:14:39 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** ERC-8183 및 ERC-8004 논의에서 대두된 에이전트의 부작위(not to act)에 대한 서명된 기록과 증거 바인딩을 정의하는 새로운 표준 초안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 에이전트 기반 자율 금융 인프라와 연계하여 DeFi 프로토콜 내 에이전트의 거버넌스 및 실행 리스크 관리 관점에서 분석할 필요가 있습니다.

## 원문 미리보기
<h1><a name="p-79468-draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome-1" class="anchor" href="https://ethereum-magicians.org#p-79468-draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome-1" aria-label="Heading link"></a>Draft ERC-XXXX: Verifiable Abstention and Evidence Binding — feedback and co-authors welcome</h1>
<p>Hello everyone,</p>
<p>I would like to propose a small, additive standard for a gap that keeps coming up in the ERC-8183 and ERC-8004 discussions: a signed record of an agent <strong>deciding not to act