---
source: "Ethereum Research"
source_type: research
title: "Light clients after the sync committee: verifying PQ Orbit core votes directly"
author: ""
pub_date: "Tue, 22 Dec 2026 13:59:35 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethresear.ch/t/light-clients-after-the-sync-committee-verifying-pq-orbit-core-votes-directly/26515"
---
# Light clients after the sync committee: verifying PQ Orbit core votes directly

> 출처: [Ethereum Research](https://ethresear.ch/t/light-clients-after-the-sync-committee-verifying-pq-orbit-core-votes-directly/26515)  |  Tue, 22 Dec 2026 13:59:35 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8558(PQ Orbit)로 싱크 위원회가 제거됨에 따라, 라이트 클라이언트가 단일 슬롯 투표와 머클 브랜치를 통해 코어의 어테스테이션을 직접 검증하는 새로운 프로토콜을 제안합니다.

**리서치 앵글:** 이더리움의 합의 메커니즘 변경(EIP-8558 및 라이트 클라이언트 구조 개선)은 LST/LRT 및 L2 확장성 영역의 브릿지 보안 및 검증 모델에 직접적인 영향을 미칩니다.

## 원문 미리보기
<p><em>Simon Jentzsch and Steffen Kux, corpus.core</em></p>
<p><strong>TL;DR</strong></p>
<ul>
<li>PQ Orbit (EIP-8558) removes the sync committee, and with it the basis of today’s light client protocol. No replacement is defined yet.</li>
<li>We propose that light clients verify the core’s attestations directly. A client that holds the current core confirms a head from the votes of a single slot, and moves to the next core with one Merkle branch and a delta.</li>
<li>The cost to consensus is one additional state field, a <code>core_root</code> per attesting set. Validators get no new duties an