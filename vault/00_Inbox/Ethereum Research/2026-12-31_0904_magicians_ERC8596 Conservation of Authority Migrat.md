---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8596: Conservation of Authority Migration Gate"
author: ""
pub_date: "Wed, 30 Dec 2026 14:04:16 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-31
sources:
  - "https://ethereum-magicians.org/t/erc-8596-conservation-of-authority-migration-gate/31037"
---
# ERC-8596: Conservation of Authority Migration Gate

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8596-conservation-of-authority-migration-gate/31037)  |  Wed, 30 Dec 2026 14:04:16 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 컨트랙트 계정의 서명 정책 변경 시 권한 그룹의 연속성을 검증하는 ERC-8596(Conservation of Authority Migration Gate) 초안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 측면에서 멀티시그와 DAO 지갑의 안전한 권한 이전 메커니즘으로 직접적인 연관성이 있습니다.

## 원문 미리보기
<p>I would like feedback on a draft interface for contract accounts that change their signing policy. Before a new policy is installed, a gate compares which groups of key holders could act under the old policy with which groups can act under the new one.</p>
<h2><a name="p-79920-motivation-1" class="anchor" href="https://ethereum-magicians.org#p-79920-motivation-1" aria-label="Heading link"></a>Motivation</h2>
<p>Multisigs and DAO executors replace signers routinely, and the usual review looks at addresses and the threshold. Neither shows who actually holds authority.</p>
<p>Take a 2-of-3 acc